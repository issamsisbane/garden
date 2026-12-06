---
type: knowledge
domain: tech
status: draft
---

# Portfolio - Traduction Pipeline

Parent : [[Portfolio]] · Voir aussi : [[GitHub Actions - Workflows]]

## L'idée

Écrire une seule fois en markdown dans le garden, puis traduire automatiquement en anglais et en français, et synchroniser les publications vers le portfolio, sans copier de fichiers à la main.

## L'implémentation

Cinq workflows GitHub Actions, chaînés avec `workflow_run` :

1. **Lint** : vérifie que chaque fichier de `content/` a le frontmatter obligatoire (`title`, `description`, `lang`, `pubDate`, `heroImage`, `badge`, `tags`) et que `lang` vaut `en` ou `fr`.
2. **Translate** : lancé sur la branche `dev` après le lint. Un script détecte les fichiers qui n'ont pas d'équivalent dans l'autre langue, puis un script Python appelle un modèle de traduction. Le prompt change selon la langue cible pour que la consigne reste précise. Le workflow ouvre une pull request vers `main` : un humain valide la traduction.
3. **Push Translations to Dev** : une fois la traduction fusionnée dans `main`, une pull request ramène les fichiers traduits vers `dev`. Le workflow Translate se relance, mais ne traduit rien de plus puisqu'il vérifie d'abord les fichiers sans traduction.
4. **Sync** : lancé sur `main` après le lint. Il copie les images (en convertissant `![[image]]` de la syntaxe Obsidian en `![](chemin)` standard), synchronise les dossiers blog et projects vers le portfolio avec `rsync`, puis ouvre une pull request dans le dépôt du portfolio.
5. Un jeton d'accès personnel, stocké en secret du dépôt, permet d'écrire dans le dépôt du portfolio.

Le choix de **deux pull requests** (une pour la traduction, une pour le retour vers `dev`) permet de corriger une traduction avant de la publier.

## Conclusion

- Des articles de blog restés sans version française ont tous été traduits en 8 minutes environ (une minute par fichier), en intégralité, y compris les plus longs.
- Réécrire le script de traduction en bash était une mauvaise idée : reprendre le script Python qui marchait déjà a été bien plus simple.
- Le code a été généré avec un assistant : il faut le relire pour le comprendre vraiment avant de le faire évoluer.
- L'automatisation retire le copier-coller, mais pas la relecture humaine de la traduction, qui reste volontaire.
