# Git - Submodules

## Initialiser (ajouter un submodule dans un repo existant)
```bash
git submodule add <url-du-remote-enfant> chemin/du/dossier-enfant
git commit -m "Ajout du submodule"
```

## Cloner un projet qui contient des submodules
```bash
git clone --recurse-submodules <url-du-parent>
```
Si déjà cloné sans l'option :
```bash
git submodule update --init --recursive
```

## Mettre à jour le submodule (récupérer les derniers commits de sa branche suivie)
```bash
git submodule update --remote chemin/du/dossier-enfant
git add chemin/du/dossier-enfant
git commit -m "Update submodule"
```

## Travailler DANS le submodule (modifier son code)
```bash
cd chemin/du/dossier-enfant
git checkout dev          # ou la branche voulue
# ... modifications ...
git add .
git commit -m "Mes changements"
git push                  # push vers le remote du submodule
```

## Répercuter le changement dans le repo parent
```bash
cd ..
git add chemin/du/dossier-enfant   # met à jour le pointeur de commit
git commit -m "Bump submodule"
git push                           # push le repo parent
```

## Pull sur le repo parent + ses submodules
```bash
git pull
git submodule update --init --recursive
```
Ou en une commande :
```bash
git pull --recurse-submodules
```

## Voir l'état des submodules
```bash
git submodule status
```

## Résumé mental
- **Repo parent** = stocke juste un *pointeur* vers un commit précis du submodule.
- **Repo enfant** = un vrai repo Git indépendant, avec son propre push/pull.
- Toute modification dans le submodule doit être **commit + push dans l'enfant**, puis **le pointeur mis à jour + commit + push dans le parent**.
</file_text>