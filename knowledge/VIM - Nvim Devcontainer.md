---
type: knowledge
domain: tech
status: draft
---

# VIM - Nvim Devcontainer

Parent : [[VIM]]

Setup minimal (fzf-lua + obsidian.nvim + marksman), équivalent de Foam/VS Code. Leader = `<espace>`.

## Navigation fichiers

Pas d'arborescence (`ctrl+e`) par défaut — navigation en fuzzy-finder :

| Touche | Action |
|---|---|
| `<space><space>` | Trouver un fichier par nom |
| `<space>/` | Grep (recherche plein texte) dans tout le vault |
| `<space>fb` | Buffers ouverts |
| `<space>fr` | Fichiers récents |
| `:Explore` ou `:Ex` ou `-` | Arbre de fichiers (oil.nvim — voir section dédiée plus bas) |

## Notes (équivalent Foam)

| Touche | Action |
|---|---|
| `<space>nn` | Nouvelle note — demande un titre, crée `0 - INBOX/<titre>.md` depuis `.foam/templates/new-note.md` |
| `<space>nd` | Note du jour — crée/ouvre `4 - JOURNAL/Daily/YYYY-MM-DD.md` depuis `.foam/templates/daily-note.md` |
| `<space>nf` | Ouvrir une note existante par titre |
| `<space>ns` | Recherche plein texte dans le vault (obsidian) |
| `<space>nb` | Backlinks de la note courante |
| `<space>nt` | Parcourir par tags |
| `<space>nr` | Renommer la note (met à jour tous les liens) |

## Liens

- Taper `[[` en insertion → autocomplétion des titres de notes existantes (valider avec `Entrée`)
- `gf` sur un `[[wikilink]]` → suit le lien ; sinon comportement normal de `gf`

## Gérer les fichiers (supprimer / créer à un endroit précis / déplacer)

`-` ouvre **oil.nvim** : le dossier parent s'affiche comme un buffer éditable, un fichier = une ligne (même binding que `oil-code` côté VS Code).

- **Supprimer** : se mettre sur la ligne, `dd`, puis `:w` (oil affiche un diff de confirmation avant d'appliquer)
- **Créer à un endroit précis** : naviguer jusqu'au dossier avec `-`/`Entrée`, ajouter une ligne avec le nom du fichier, `:w` — ou plus direct : `:e chemin/vers/dossier/Mon Titre.md` puis `:w`
- **Renommer** : éditer le texte de la ligne, `:w`
- **Déplacer vers un autre dossier** : ouvrir oil dans un split sur le dossier de destination (`:vsplit | Oil chemin/destination`), `yy` sur la ligne source, aller dans l'autre fenêtre, coller (`p`), `:w` dans les deux
- `g?` dans un buffer oil → liste toutes les actions disponibles

## Autres

| Touche | Action |
|---|---|
| `-` | Explorateur de fichiers (oil.nvim) |
| `<space>gg` | Lazygit dans un split |
| `K` | Hover (infos LSP marksman) |
| `gd` / `gr` | Goto definition / references (marksman) |
| `<space>rn` | Renommer un symbole (LSP) |

Le texte est centré automatiquement au démarrage (largeur 120 colonnes, comme "Toggle Centered Layout" de VS Code) via no-neck-pain.nvim — `:NoNeckPain` pour toggle si besoin.

## Technique

- Config : `.devcontainer/nvim/` dans le repo (copiée dans `~/.config/nvim` à chaque (re)création du conteneur)
- Outils installés via `mise.toml` à la racine du repo (`mise install`)
- `<space>nn`/`<space>nd` utilisent `.devcontainer/nvim/lua/foam_notes.lua`, qui relit directement `.foam/templates/*.md` (variables `$FOAM_TITLE`, `$FOAM_DATE_*`) — pas le moteur de templates d'obsidian.nvim
- `note_id_func` est forcé à retourner le titre tel quel (pas de slug/tirets) pour rester cohérent avec Foam
- La complétion `[[` passe par `blink.compat` (obsidian.nvim n'a que des sources nvim-cmp classiques, pas de source blink native)
