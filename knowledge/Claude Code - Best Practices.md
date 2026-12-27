---
type: knowledge
domain: tech
status: raw
---

# Claude Code - Best Practices

Parent : [[Claude Code]]

Source : documentation Claude Code (copie, à reformuler).

## Piloter des sessions longues

Cadrer le travail d'abord avec le mode plan

Piloter pendant que Claude travaille

Une fois que Claude est en cours d'exécution, vous disposez de plusieurs moyens pour le maintenir dans la bonne direction. Le premier est la compaction.
Compact

Compact résume votre conversation, utilise ce résumé comme nouveau contexte, et supprime les anciens messages. Cela libère votre fenêtre de contexte afin que Claude puisse continuer. Le risque est qu'un élément important soit omis du résumé, et que Claude s'écarte de sa trajectoire.

N'exécutez donc pas simplement /compact seul. Ajoutez des instructions après la commande pour indiquer à Claude comment résumer. Par exemple, si vous avez terminé le débogage il y a un moment et que seules certaines modifications d'API vous intéressent désormais, dites-le :
/compact Concentre-toi sur l'implémentation de l'option --version

Tout ce que vous écrivez après la commande détermine ce que le résumé conserve. C'est votre volant de pilotage pour le contexte.
Rewind

Lorsque Claude s'engage dans la mauvaise direction, vous n'avez pas besoin de le reformuler pour vous en sortir. Rewind vous ramène à votre dernier point de contrôle. Chaque requête utilisateur crée un point de contrôle auquel vous pouvez revenir. Pour ouvrir le menu, appuyez deux fois sur Échap sur une requête vide.

Depuis le menu Rewind, vous disposez de plusieurs options :

    Restaurer le code et la conversation - revenir en arrière sur les deux à la fois.
    Restaurer la conversation - revenir en arrière uniquement sur la discussion.
    Restaurer le code - revenir en arrière uniquement sur les fichiers.
    Résumer à partir d'ici - résume tout ce qui suit le point de contrôle. Idéal si vous avez eu une conversation annexe et souhaitez simplement libérer de l'espace.
    Résumer jusqu'ici - résume tout ce qui précède le point de contrôle. Idéal lorsque vous avez eu une longue phase de préparation que vous souhaitez compresser, tout en conservant intactes les parties d'implémentation.

Laisser Claude fonctionner de manière plus autonome

Tout ce qui précède suppose que vous êtes impliqué de près, en observant et en corrigeant. Si vous souhaitez quelque chose de plus autonome, il y a goal et loop.
Goal

Goal définit une condition d'achèvement. Vous décrivez à quoi ressemble le fait d'être « terminé », et Claude continue de travailler sur plusieurs tours jusqu'à ce qu'un évaluateur rapide confirme que ces conditions sont remplies. Il ne s'arrêtera pas simplement la première fois qu'il pense avoir terminé.

Pour l'annuler, exécutez /goal clear. Une contrainte importante : l'évaluateur ne lit que la transcription. Votre condition doit donc être vérifiable à partir de la sortie que Claude produit réellement, comme les résultats d'une exécution de tests.
Loop

Loop exécute une requête à intervalle entre les tours, fixe ou auto-rythmé. Utilisez-le pour interroger quelque chose d'externe, comme une exécution CI ou un déploiement, et agir lorsque l'état change.

Pour arrêter une boucle auto-rythmée pendant qu'elle attend sa prochaine exécution, appuyez sur Échap. Une boucle à intervalle fixe continue de s'exécuter jusqu'à ce que vous demandiez à Claude de l'annuler ou que sept jours s'écoulent.

Il existe un fichier utile à connaître. Un fichier .worktreeinclude à la racine du dépôt répertorie les fichiers ignorés par git à copier dans chaque worktree. Cela est utile pour des éléments comme un fichier de variables d'environnement ou une configuration locale dont vous avez besoin dans chaque worktree, mais que vous ne souhaitez pas valider dans le contrôle de version.

Pour récapituler

Gérer les sessions longues de Claude Code se résume à quelques habitudes :

    Cadrez votre travail d'abord, puis pilotez.
    Orientez votre compaction pour que le résumé conserve ce qui compte.
    Utilisez le menu Rewind pour corriger la trajectoire lorsque Claude s'écarte.
    Définissez un objectif lorsque vous pouvez mieux décrire ce qu'est « terminé » que les étapes à suivre.
    Exécutez du travail en parallèle dans des worktrees.

Faites cela, et vous pourrez faire confiance à une longue exécution sans surveiller chaque étape.


## Claude.md

D'abord, demandez-vous si CLAUDE.md est même le bon outil

Avant d'écrire une règle, demandez-vous si elle a sa place dans CLAUDE.md. Certaines règles relèvent de l'orientation, et d'autres sont des lignes dures qui ne doivent jamais être franchies. Ce sont deux tâches différentes.

Prenez une règle comme « ne jamais pousser sur main ». Si vous la mettez dans CLAUDE.md, vous espérez que Claude la lit et la respecte. La plupart du temps, ce sera le cas. Mais « la plupart du temps » n'est pas suffisant pour quelque chose d'aussi risqué. Une règle dure de ce genre a plutôt sa place dans un hook pre-tool-use.

La différence compte. Un hook est du code qui s'exécute avant que Claude n'effectue une action, et il peut réellement bloquer cette action. Donc même si Claude tente de pousser sur main, le hook l'en empêche. C'est une véritable mise en application, pas une demande polie. Déplacez vos règles dures vers des hooks et laissez CLAUDE.md gérer les conventions plus souples.
Les quatre emplacements

CLAUDE.md n'est pas qu'un seul fichier posé dans votre projet. Il peut exister à quatre endroits, et Claude les charge tous ensemble au démarrage. Rien n'est écarté, et ils s'empilent.

Voici à quoi sert chacun d'eux :

    Politique gérée — le fichier au niveau de l'organisation que votre équipe plateforme contrôle. Vous ne pouvez pas l'exclure, donc la politique de l'organisation est toujours en jeu.
    Utilisateur — vos préférences personnelles qui vous suivent sur chaque projet, sur votre machine.
    Projet — le fichier partagé avec votre équipe, intégré dans le dépôt.
    Local — ignoré par git. Vos notes personnelles pour ce dépôt uniquement.

La formulation, voilà ce qui fait tenir les règles

Une fois que vous avez décidé qu'une règle a sa place dans CLAUDE.md, le fait que Claude l'applique réellement ou non dépend de la façon dont vous la formulez. La plupart des règles échouent parce qu'elles sont vagues. Voici comment y remédier.

Quand vous dites à Claude de ne pas faire quelque chose, dites-lui quoi faire à la place. Sinon, vous laissez la porte ouverte.

Des mots comme « IMPORTANT » et « TU DOIS » sauvent rarement une règle que Claude continue de manquer. Les modèles actuels suivent une ligne formulée simplement, et accumuler l'emphase a surtout pour effet de pousser Claude à sur-appliquer la règle. Si une règle ne peut souffrir aucune exception, transformez-la en hook. Si elle se perd, raccourcissez le fichier.

L'essentiel à retenir

Traitez votre CLAUDE.md comme du code de production. Si vous ne pouvez pas justifier une ligne, supprimez-la. Pour garder le fichier sobre et suivi :

    Déplacez les règles dures vers des hooks, là où elles sont réellement appliquées.
    Organisez les longs fichiers avec des importations (rappelez-vous simplement qu'elles ne réduisent pas le contexte).
    Rendez chaque règle précise et vérifiable, et nommez le remplacement.
    Formulez les règles simplement plutôt que d'ajouter de l'emphase.
    Continuez de réviser le fichier chaque fois que Claude se trompe.

L'idée générale est simple. Plus le fichier est sobre, plus Claude en suit le contenu.

## Skills de verification

Pourquoi une Compétence de vérification est celle à construire en premier

Pensez à la façon dont vous vérifiez habituellement le travail de Claude. Vous lui demandez de refactoriser quelque chose, il termine, puis vous devez vous rappeler de vérifier à nouveau. Peut-être lui demandez-vous d'exécuter les tests. Peut-être lisez-vous vous-même le diff. Le problème, c'est que cette vérification dépend du fait que vous vous en souveniez. Sautez cette étape une seule fois, et du mauvais code passe entre les mailles du filet.

Tout le flux se déroule sans que vous ayez à le demander. La description de la Compétence est ce qui la déclenche, et une fois déclenchée, elle suit les mêmes étapes à chaque fois.

Un dossier de Compétence peut contenir plus que des instructions

Une Compétence n'est pas qu'un simple fichier SKILL.md. Le dossier qui l'entoure peut contenir d'autres éléments, et c'est ce qui rend les Compétences utiles pour la vérification.

    Déposez un reference.md à côté de SKILL.md pour le contenu détaillé, puis faites-y un lien depuis SKILL.md. Claude ne le lit que lorsqu'il a besoin de cette profondeur. Votre fichier principal reste court.
    Placez aussi des scripts dans le dossier. Claude les exécute plutôt que de charger leur contenu dans le contexte. Cela signifie qu'une Compétence peut embarquer son propre outillage, comme un check.sh qui exécute tous les contrôles.

À retenir : gardez SKILL.md lui-même léger. Déplacez le contenu lourd (les longues explications et les scripts exécutables) dans des fichiers annexes. Le fichier léger décrit quoi faire. Les fichiers annexes contiennent la profondeur et les outils.
Quelle surface d'instruction porte quelle règle

À ce stade, vous disposez de trois endroits où placer des instructions, et il est facile de les confondre. Voici un moyen rapide de les distinguer.

Les conventions qui s'appliquent en permanence, comme les règles de nommage ou l'emplacement des fichiers, appartiennent à votre fichier CLAUDE.md. Les procédures et le contenu de référence liés à un type de tâche particulier appartiennent à une Compétence.

Il existe un troisième cas. Une règle que Claude ne doit absolument pas pouvoir contourner appartient à un hook, et non à l'un des deux précédents. En effet, CLAUDE.md et les Compétences sont tous deux des instructions que Claude suit, tandis qu'un hook est du code qui s'exécute réellement. Si le non-respect de la règle n'est pas acceptable, ne laissez pas cela dépendre du simple suivi d'instructions.
Récapitulatif

Une Compétence est un dossier contenant un SKILL.md : un nom, une description qui la déclenche, et la procédure elle-même. Seules les descriptions sont chargées dans le contexte jusqu'à ce qu'une Compétence soit nécessaire, donc il y a peu de coût à packager chaque procédure que vous répétez.

Commencez par la vérification. Construisez la Compétence, intégrez-la dans le .claude/skills de votre projet, et désormais toute l'équipe hérite de la même démarche. Le travail de chacun est vérifié de la même manière, automatiquement, sans que personne n'ait à se souvenir de le demander.

## Hooks

Les hooks apportent un contrôle déterministe que CLAUDE.md ne peut pas garantir, puisqu’ils s’exécutent systématiquement plutôt que d’être une simple instruction que le modèle interprète. Réservez PreToolUse aux blocages de sécurité, PostToolUse aux vérifications et au formatage, et testez toujours vos scripts avec une entrée JSON simulée avant de les déployer en équipe.

https://github.com/decider/claude-hooks
https://blakecrosley.com/fr/blog/claude-code-hooks-explained
https://blakecrosley.com/fr/
