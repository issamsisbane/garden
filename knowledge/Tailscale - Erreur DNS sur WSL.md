---
type: knowledge
domain: tech
status: draft
---

# Tailscale - Erreur DNS sur WSL

Parent : [[Tailscale]]


Le DNS ne fonctionnait plus sur ma WSL de windows alors que tailscale est bien installé.

C'était parceque j'ai ferme et reouvert une fenetre WSL. Et la conf WSL DNS resolv.conf a été réécrite par dessus la conf tailscale d'où le problème.

Pour résoudre le soucis il suffit de faire : 

```bash
sudo tailscale down
sudo tailscale up --accept-dns=true
```
