# Garden (submodule, public)

Ce dépôt est un submodule git **visible au travail** et publié sur le portfolio. Il doit rester autonome.

## Règles strictes
- **Aucune donnée perso** (santé, famille, finances, candidatures, accès, infos du homelab sensibles). Le contenu non-tech reste accepté s'il est public et publiable.
- **Aucun lien vers le dépôt principal.** Les sources sont citées en texte simple (auteur, titre, URL).
- Seules les notes `status: evergreen` vont dans `content/`.

## Structure
- `knowledge/` : savoir à plat, une note par sujet. Nommage `Sujet` (hub) / `Sujet - Aspect`, chaque `Sujet - Aspect` lie `[[Sujet]]`.
- `content/` : publications (`blog`, `posts`, `projects`), avec référence aux notes de savoir d'origine.
- `resources/` : ancien contenu de suivi de sources (BOOKS, COURSES, POSTS, CHALLENGES), conservé en l'état.

## Frontmatter
`type`, `domain`, `status` (raw | draft | evergreen). Contenu copié = bloc `> citation` + source.

L'agent propose avant de réorganiser et ne supprime jamais de note.
