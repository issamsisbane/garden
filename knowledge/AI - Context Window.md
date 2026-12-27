---
type: knowledge
domain: tech
status: draft
---

# AI - Context Window

Parent : [[AI]]

Quand on discute avec un modèle, on a notre question ou demande qui est envoyé avec ce qu'on appelle une context window.

Cette context window contient : 
- Historique de la conversation (messages précédents IA et user)
- le prompt et instruction générales (CLAUDE.md)
- Les fichiers partagés
- Le code qui a été écrit et les fichiers lu par l'IA si c'est dans le terminal par exemple...

Une bonne compréhension et gestion de cette contexte window est importante car la réponse de l'IA est grandement influencé par ce contexte.

En effet, le modèle à besoin d'assez de contexte pour pouvoir répondre correctement au besoin mais il ne faut pas non plus le noyer de contexte car dans ce cas la qualité de la réponse peut être impacté.

Et la context window n'étant pas illimité, si on charge trop de contexte on peut perdre les éléments importants nécessaire pour l'IA.

Ainsi, une bonne pratique est d'utiliser des sous-agents quand on veut faire des taches spécifiques et garder quand même notre contexte. 

Cela va permettre de garde le contexte de la discussion actuelle propre et de charger un nouvelle agent qui aura sa propre context window.


