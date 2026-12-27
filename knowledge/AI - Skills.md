---
type: knowledge
domain: tech
status: draft
---

# AI - Skills

Parent : [[AI]]

On peut definir comment notre agent va travailler. Exemple qu'est ce qu'il va lancer comme commande s'il veut installer kubectl par exemple.

Par défaut on pourrait le mettre dans le system prompt de notre agent.

Le problème c'est que ça va venir polluer notre contexte.

Le mieux c'est donc de créer des skills. C'est petit script bash ou bien des fichiers md d'instructions pour faire des tâches particulières qui ne seront lancés que au moment de créer la tâche.


