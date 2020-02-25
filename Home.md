### Prérequis à installer

* Visual Studio Code
* NodeJS

### Tutoriels à suivre

* JavaScript : https://odyssey.sdlm.be/ (partie 1)
* TypeScript : https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html et http://pierreterrat.com/typescript-introduction-aux-classes/
* Phaser 3 : https://web-mmi.iutbeziers.fr/24hMMI/wordpress/index.php/2019/04/13/phaser-3-creer-son-premier-jeu-phaser-complet-en-partant-de-rien/
* Git : https://rogerdudler.github.io/git-guide/index.fr.html

### Liens utiles

* Discord : https://discord.gg/yDgJKP
* Examples Phaser 3 : https://phaser.io/examples
* Docs Phaser 3 : https://photonstorm.github.io/phaser3-docs/
* Éditeur de sprites en ligne : https://www.piskelapp.com
* Générateur de sons en ligne : https://jfxr.frozenfractal.com
* Éditeur de musique en ligne : https://beepbox.co

### Pour info...

Fichiers dans le projet qu'on ne devrait a priori pas avoir à toucher mais c'est toujours utile de savoir ce qu'ils font là :

* `.gitignore` : Sert à lister les fichiers à ne pas sauvegarder dans Git
* `package.json` : Sert à lister les dépendances JavaScript ainsi que les commandes "npm run ..." personnalisées qu'on veut pouvoir exécuter
* `package-lock.json` : Sauvegarde automatique de toute l'arborescence des dépendances JavaScript
* `tsconfig.json` : Fichier de configuration de TypeScript.
* `webpack.config.js` : Fichier de configuration Webpack, qui permet l'assemblage du fichier `dist/bundle.js` qui rassemble tout le code du jeu en un seul fichier.
* `src/custom.d.ts` : Fichier de définitions TypeScript, permet d'avoir accès à tous les types et la documentation de Phaser depuis le code.