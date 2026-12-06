---
type: knowledge
domain: tech
status: draft
---

# Notes Taking System - Backup Cron

Parent : [[Notes Taking System]]

Un cron pour commit et push toutes les 5 mins : 

```bash
*/5 * * * * cd /chemin/vers/ton/repo && git add -A && git commit -m "vault backup(perso): $(date '+\%Y-\%m-\%d \%H:\%M')" && git push
```

Je préfère utiliser cron car j'ai toujours mes notes soit sur une VM soit sur la WSL.
