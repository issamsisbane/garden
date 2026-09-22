<!-- Error: 503 UNAVAILABLE. {'error': {'code': 503, 'message': 'This model is currently experiencing high demand. Spikes in demand are usually temporary. Please try again later.', 'status': 'UNAVAILABLE'}} -->

# Un outil pour prévisualiser les ApplicationSets Argo CD hors cluster

_Notes de parcours. Rédigé pour moi-même et pour la prochaine personne qui
reprendra le sujet. Le gros du fouillage dans le code source d'Argo CD et le
premier jet de l'outil ont été faits en pair avec Claude ; j'ai gardé la main
sur les choix (version épinglée, périmètre, packaging) et j'ai tout revérifié en
conteneur._

## 1. Ce que je voulais

Un garde-fou en CI (et en local avant de pousser) qui répond à **une seule
question** : _quelles `Application` cet `ApplicationSet` va-t-il générer ?_
Nom, `project`, `repoURL`, `path`/`chart`, `targetRevision`, `destination`,
clusters ciblés par le selector, valeurs interpolées dans `template:`.

Contraintes que je me suis fixées :

- **pas de vrai cluster Kubernetes** ;
- **pas d'install Argo CD complète** ;
- **pas de Docker-in-Docker** dans le runner CI ;
- rapide, un binaire, une image.

Je ne cherche **pas** le rendu final des manifests Helm/Kustomize — ça, ça passe
forcément par `argocd-repo-server`. Juste la liste des Applications et leurs
champs.

Il est très facile de faire des erreurs avec les generateurs ApplicationSet. L'idée est donc de limiter le plus possible ces erreurs en ayant la génération visible directement dans la CI.

## 2. Première piste : kwok + `argocd appset generate --core`

Le plan initial : simuler l'API Kubernetes avec **kwok** (Kubernetes WithOut
Kubelet, en `--runtime=binary`, sans Docker), y injecter de faux `Secret` de
clusters, et lancer `argocd appset generate --core` dessus. `--core` fait tourner
le serveur API d'Argo CD en process, sans déploiement. C'est le script
`test-appset.sh` + le `Dockerfile` à la racine.

### 2.1 Les obstacles franchis

Dans l'ordre, chacun réglé :

1. CRDs manquantes → j'applique `application-crd`, `applicationset-crd`,
   `appproject-crd` épinglées sur la version d'Argo CD.
2. `--core` cherche des ConfigMaps/Secrets → je crée `argocd-cm` et
   `argocd-secret` minimaux dans le namespace `argocd`.
3. Bug historique de `--core` : `no kind is registered for the type
   v1alpha1.AppProject in scheme`. Corrigé côté Argo CD par les PR **#20717** et
   **#21170**, présents dès **v2.13**. Il faut donc une CLI récente. Nécessaire
   mais **pas suffisant**.

### 2.2 Le mur

Une fois tout ça en place, erreur fatale, **avant même qu'un generator ne
tourne** :

```
{"level":"fatal","msg":"cannot find ready pod with selector:
[app.kubernetes.io/name=argocd-repo-server] - use the --{component}-name flag ..."}
```

### 2.3 Pourquoi exactement (trace dans le code d'Argo CD, v3.5.1 ≈ `master` au 2026-09)

Ce n'est **ni** la génération des ApplicationSets, **ni** le generator `git` qui
réclame le repo-server ici. C'est le **bootstrap du serveur API in-process** :

1. `argocd appset generate --core`
   → `headless.NewClientOrDie` → `MaybeStartLocalServer` → `server.NewServer(...)`
   (`cmd/argocd/commands/headless/headless.go`).
2. `server.NewServer` construit **inconditionnellement** le service de
   **notifications** :
   `argocdService, err := service.NewArgoCDService(..., opts.RepoClientset)`
   puis `errorsutil.CheckError(err)` (`server/server.go`, ~ligne 375).
3. `util/notification/argocd/service.go` → `NewArgoCDService` ouvre la connexion
   repo-server **dans son constructeur, en eager** :
   `closer, repoClient, err := repoClientset.NewRepoServerClient()`.
4. En `--core`, `RepoClientset` est un `forwardRepoClientset` dont
   `NewRepoServerClient()` fait
   `kubeutil.PortForward(8081, ns, ..., "app.kubernetes.io/name=argocd-repo-server")`.
5. `PortForward` → `selectPodForPortForward` (`util/kube/portforwarder.go`) exige
   un `Pod` **`Running` et `Ready`** portant ce label. kwok ne fait tourner
   **aucun conteneur** → aucun pod ne matche → l'erreur remonte telle quelle,
   `errorsutil.CheckError` la passe à `log.Fatal`, le process meurt.

Ce chemin existe depuis au moins Argo CD **v2.11**. Ça n'a rien de spécifique à
`appset generate` : **tout `argocd <cmd> --core` qui démarre le serveur local
exige un pod `argocd-repo-server` réellement joignable par port-forward**. Il
n'existe pas de flag pour pointer une adresse repo-server en `--core`
(contrairement à `--server=host:port` hors `--core`), et `--repo-server-name` ne
change que le label recherché.

Détail qui m'a fait perdre du temps : sur les tickets GitHub, des gens disent que
`list` / `clusters` / `matrix` marchent en `--core`. Oui — mais **contre une
vraie install Argo CD**, avec un vrai repo-server derrière. Sur kwok, non.

### 2.4 Conclusion sur kwok

Impasse pour mon besoin. `argocd-diff-preview` (l'outil de référence pour ce cas
d'usage) monte le socket Docker pour créer un cluster kind à la volée
précisément pour cette raison — c'est ce que je voulais éviter. Le `Dockerfile`
racine et `test-appset.sh` sont **conservés comme trace**, ils n'aboutissent pas.

## 3. Le pivot : appeler le code des generators d'Argo CD directement

### 3.1 L'idée

La partie qui m'intéresse (`list`, `clusters`, `matrix`, `merge` + rendu de
`template:`) est de la pure substitution de paramètres. Le generator `clusters`
ne fait que lire des `Secret` via l'API K8s. Aucun de ces generators ne touche
Git ni le repo-server.

Donc : un petit binaire Go qui **importe les packages internes d'Argo CD** et les
fait tourner contre des **fake clients Kubernetes en mémoire** préchargés de faux
`Secret` de clusters. C'est littéralement le même code qu'Argo CD → pas de risque
de divergence sur `goTemplate`, Sprig, la normalisation des clés, etc.

C'est dans `generator/` (`argocd-appset-render`).

Vu l'idée du projet et n'ayant pas des tonnes de soirées libre devant moi j'ai demandé à Claude de me coder cela.

### 3.2 Les détails qui coincent

- **`services.Repos` en stub.** `GetGenerators` veut un `services.Repos` (le
  client repo-server). Le constructeur `NewArgoCDService` panique si on lui passe
  `nil` (il fait `db.GetRepository` sur une interface nil). J'ai écrit un stub à
  deux méthodes qui **échoue explicitement** avec un message mentionnant
  `repo-server` dès qu'un generator `git`/`files` l'appelle.

- **AppProjects à semer.** Le generator `git` va chercher l'`AppProject` du
  template (pour les réglages de vérification de commit) **avant** d'appeler le
  repo-server. Sans projet → erreur `appprojects.argoproj.io "default" not found`
  qui masque la vraie limite. Je sème donc `default` + le projet référencé par le
  template dans le fake client.

- **Forme exacte des Secrets.** Comme `argocd cluster add` : labels =
  `{argocd.argoproj.io/secret-type: cluster}` + les labels du mock ; `Data` =
  `name`, `server`, `config: "{}"`.

- **Sortie propre.** Le fake client vide `apiVersion`/`kind` → je les rétablis
  (`argoproj.io/v1alpha1` / `Application`). Je supprime aussi le bloc `status:`
  toujours vide, pour un YAML directement `kubectl apply`-able (comme
  `argocd appset generate`).

### 3.3 Packaging

`generator/Dockerfile`, multi-stage :

1. `golang:1.25-bookworm` : `go vet` + `go test` + `go build -trimpath` (le
   build échoue si les tests échouent) ;
2. `gcr.io/distroless/static-debian12:nonroot` : juste le binaire.

Image finale ~102 Mo (Argo CD tire un gros arbre de deps, le binaire est gros).
**Aucun** kwok, serveur API, repo-server, cluster ni Docker dedans.

## 4. Vérification

En conteneur `golang:1.25` puis via `podman build ./generator` :

- `go vet` OK, `go test ./...` → **`ok`** (4 tests : `clusters`, `list`,
  `matrix` + `goTemplate`, `git` rejeté).
- Sur `myappset.yaml` + `mock-clusters.yaml` : produit exactement
  `staging-eu-guestbook` et `staging-us-guestbook` (le cluster `prod-eu` est
  écarté par le selector `env: staging`), avec les bons `server` et
  `targetRevision` résolus depuis les labels de cluster.
- `git-appset.yaml` : échec net, `... needs a real argocd-repo-server ...`,
  code retour 1.

### Utilisation

```bash
podman build -t argocd-appset-render ./generator
podman run --rm -v "$PWD:/work:z" argocd-appset-render \
  --clusters /work/mock-clusters.yaml -o yaml /work/myappset.yaml
```

`--clusters` prend un fichier au **même schéma** que `mock-clusters.yaml`
(`{clusters: [{name, server, labels, annotations, project}]}`). Plusieurs
ApplicationSets acceptés en arguments. `-o yaml|json`, `-n` pour le namespace
contrôleur (défaut `argocd`).

## 5. Ce que j'ai appris sur les generators en testant

En itérant sur `myappset.yaml`, quelques pièges génériques d'Argo CD (l'outil ne
fait que reproduire fidèlement ses erreurs) :

- **`goTemplate` obligatoire pour la syntaxe Go.** `{{ index .metadata.labels
  "..." }}` n'est interprété que si `spec.goTemplate: true`. Sinon c'est le
  moteur fasttemplate (`{{clé}}` simple), qui **laisse l'expression telle
  quelle** → valeur identique partout. En mode goTemplate il faut aussi passer
  les placeholders du `template:` en `{{.name}}`, `{{.server}}`.

- **`merge` = jointure 1:1.** Avec `mergeKeys`, la clé doit être **unique dans
  chaque generator enfant**, y compris le generator « de base » (`clusters`).
  Deux clusters sur la même version k8s → `parameters ... were not unique by the
  given mergeKeys`. Si des clusters peuvent partager une valeur, `merge` n'est
  pas le bon outil.

- **`index` vs `missingkey=error`.** `index m "clé-absente"` renvoie `nil`
  silencieusement (sérialisé `null`). En revanche `.champAbsent` sur une map
  **avec** `goTemplateOptions: ["missingkey=error"]` lève une erreur dure
  (`map has no entry for key "..."`).

- **`matrix` = produit cartésien.** Nombre d'Applications = |params génA| ×
  |params génB|. Les sous-générateurs tournent indépendamment (le 2e peut juste
  interpoler ses champs avec les params du 1er). Conséquence : **toute clé
  utilisée dans le `template:` doit exister sur TOUS les param sets produits** →
  les données transverses (tables de versions, config commune) vont dans **un
  seul** élément de `list`, jamais réparties sur plusieurs éléments (sinon
  chaque param set n'en a qu'une moitié → `map has no entry for key`).

- Le nombre de **sources** d'une Application vient de `template.spec.sources`,
  pas du matrix. Pour « 1 Application par (cluster × chart) », il faut mettre les
  charts comme 2e dimension du matrix (éléments de `list` **auto-suffisants**) et
  un template mono-source.

## 6. Limites et suite

- **`git` / `pullRequest` / `scmProvider`** : accès réseau réel obligatoire
  (repo-server pour `git` ; API GitHub/GitLab pour les deux autres). Non couvert.
  Piste : alimenter le generator `git` par un **appel HTTP direct** à l'API du
  forge (arborescence du repo), indépendamment de `generator/`.
- **Suivre une version d'Argo CD > v3.2.0** : nécessite de vendoriser
  `gitops-engine` (cf. §3.2).
- **`clusterDecisionResource` / `plugin`** : non câblés (CRD tierce / plugin
  externe).

Ce n'est pas du tout un outil qu'on peut utiliser facilement. Il va falloir suivre le developpement d'argoCD et mettre à jour à chaque fois qu'il y a une mise à jour. C'est beaucoup trop de travail pour le peu que je veux faire et que j'ai besoin.

C'était amusant de tester ce qu'il était possible de faire et surtout de vibecoder car je n'ai pas forcément l'habitude de le faire.