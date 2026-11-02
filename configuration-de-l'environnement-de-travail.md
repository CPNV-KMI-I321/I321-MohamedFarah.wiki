# Configuration de l'environnement de travail

## Git SCM
Git est un système de gestion de versions (VCS) distribué. Il permet de suivre l'historique du code et de le publier sur GitHub. [1]
- Téléchargement : https://git-scm.com/downloads
- Installation : lancer l'installeur avec les options par défaut.

Preuve :
```
git --version
git version 2.53.0.windows.2
```

## WebStorm
WebStorm est l'IDE (environnement de développement intégré) de JetBrains pour JavaScript et Node.js. [2]
- Téléchargement : https://www.jetbrains.com/webstorm/download/
- Installation en ligne de commande (Windows) : `winget install --id JetBrains.WebStorm -e`
- Licence étudiante : https://www.jetbrains.com/community/education/#students

Preuve (Help → About) :
```
WebStorm 2026.2.4
```

## Node.js
Node.js est un environnement d'exécution JavaScript qui permet d'exécuter du JavaScript côté serveur (pour créer notre API). [3]
- Téléchargement : https://nodejs.org/ (version LTS)

Preuve :
```
node --version
v24.19.0
```

## NPM
NPM est le gestionnaire de paquets (dépendances) de JavaScript. Il est installé automatiquement avec Node.js. [4]
- Documentation : https://docs.npmjs.com/

Preuve :
```
npm --version
11.16.0
```

## Sources
1. Git — À propos de la gestion de version : https://git-scm.com/book/fr/v2/D%C3%A9marrage-rapide-%C3%80-propos-de-la-gestion-de-version
2. JetBrains — WebStorm : https://www.jetbrains.com/webstorm/
3. Node.js — Introduction à Node.js : https://nodejs.org/en/learn/getting-started/introduction-to-nodejs
4. npm Docs — About npm : https://docs.npmjs.com/about-npm