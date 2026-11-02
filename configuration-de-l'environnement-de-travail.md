# Configuration de l'environnement de travail

## Git SCM
Git est un système de gestion de versions (VCS). Il permet de suivre l'historique du code et de le publier sur GitHub.
- Téléchargement : https://git-scm.com/downloads
- Installation : lancer l'installeur Windows avec les options par défaut.

Preuve :
```
git --version
git version 2.53.0.windows.2
```

## WebStorm
WebStorm est l'IDE (environnement de développement) de JetBrains pour JavaScript et Node.js.
- Téléchargement : https://www.jetbrains.com/webstorm/download/
- Installation en ligne de commande : `winget install --id JetBrains.WebStorm -e`
- Licence étudiante : https://www.jetbrains.com/community/education/#students

Preuve (Help → About) :
```
WebStorm 2026.2.4
```

## Node.js
Node.js permet d'exécuter du JavaScript côté serveur (pour créer notre API).
- Téléchargement : https://nodejs.org/ (version LTS)

Preuve :
```
node --version
v24.19.0
```

## NPM
NPM est le gestionnaire de dépendances de JavaScript. Il est installé automatiquement avec Node.js.
- Documentation : https://docs.npmjs.com/

Preuve :
```
npm --version
11.16.0
```