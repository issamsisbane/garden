---
type: knowledge
domain: tech
status: draft
---

# AI - Agents et Workflows

Parent : [[AI]]

Un agent IA c'est juste une "interface" qui permet d'accèder à un modèle IA.

L'agent va contenir toute une logique : 
- Gestion de la memoire
- Historique des conversations
- Fourniture des fichiers

Et c'est l'agent qui est responsable de communiquer avec le modèle avec un langage qu'il comprends.

Cette interface est indispensable sinon il serait compliqué de communiqué directement avec le modèle.

On utilise aussi le mot Agent IA dans un autre contexte.

## 1 - Dicussion via Chat

On peut discuter directement avec un modèle via cu chat avec le modèle en lui fournissant des prompts.

Un prompt c'est des instructions que l'on fournit à l'IA décrivant notre requête.

## 2 - Workflow

On peut aussi mettre en place des workflows particuliers pour des tâches précises que l'on veut que l'IA fasse par nous.

Par exemple : "trie mon inbox de mail et dis moi ce qui est important que je regarde"

Où on va avoir un prompt détaillé et possiblement des instructions et des exemples pour arriver à nos fins.

Un workflow va vraiment désigner quelque-chose de précis où on va pouvoir définir la sortie au préalable.

## 3 - Agent IA

On peut aussi créer ce que l'on appelle un Agent.

Un agent va aussi nous aider dans nos tâches mais il va être beaucoup plus autonome.
La tâche que l'on va lui fournir est moins prévisible sur la sortie.

Exemple : "Tu es un expert Kubernetes, ton rôle est troobleshooter les clusters et les problèmes avec les pods"

On est pas sur quelque-chose de prévisible et on a besoin que notre Agent puisse prendre des libertés pour résoudre sa tâche.

On a pas forcément besoin de créer un Agent pour toute nos tâches.

## Comment choisir ?

Le mieux est d'aller au plus simple quand on veut faire quelque-chose avec de l'IA et de ne complexifié la manière de travail que lorsque c'est nécessaire.

Un workflow ça va être quand on une idée assez précise du plan et de ce que doit faire l'IA.

On va passer sur un agent quand on ne sait pas justement et qu'on veut laisser des libertés à l'agent.


## Garde-fou

Gitleaks pour eviter de balancer des secrets sur Git

Comment limiter l'accès au credentials ou à des donnés sensibles par l'agent ?


Un devpod pour chaque workflow ?
