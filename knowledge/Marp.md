---
created: "2026-09-01"
---

# Marp

https://marpit.marp.app/image-syntax

## Marp sur VM Ubuntu Server (sans GUI) — Setup export + preview
 
### 1. Installer un navigateur pour l'export PDF/PPTX
 
Sur une VM headless, `apt install firefox` installe un wrapper **snap** qui ne
fonctionne pas avec Puppeteer (utilisé par Marp) → erreur `TimeoutError:
Timed out ... waiting for the WS endpoint URL`.
 
Il faut installer **Google Chrome** (le vrai .deb, pas snap/chromium).
 
```bash
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | \
  sudo gpg --dearmor -o /usr/share/keyrings/google-chrome.gpg
 
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome.gpg] http://dl.google.com/linux/chrome/deb/ stable main" | \
  sudo tee /etc/apt/sources.list.d/google-chrome.list
 
sudo apt update
sudo apt install google-chrome-stable
```
 
### 2. Servir un fichier HTML exporté avec Python
 
Le HTML exporté par Marp reste sur la VM et n'est pas directement ouvrable
depuis la VM (pas de GUI). Solution : serveur HTTP local + port forwarding
VS Code.
 
#### Lancer le serveur
 
Dans le dossier contenant le `.html` exporté (et ses images si non embarquées) :
 
```bash
python3 -m http.server 8080
```
 
Il faut laisser ce terminal ouvert - le serveur tourne tant qu'il n'est pas arrêté
(Ctrl+C).

#### Accéder au fichier
 
```
http://localhost:8080/slides.html
```
 
VS Code gère le tunnel SSH automatiquement — rien à configurer côté
VirtualBox ou réseau.