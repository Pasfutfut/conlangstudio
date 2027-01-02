<div align="center">
  <img src="icon.png" width="96" alt="App icon">
  <h1>Conlang Studio</h1>
  <p>A conlang creation site.</p>
  <a href="https://github.com/Pasfutfut/conlangstudio/releases">Releases</a> ·
  <a href="LICENSE">GPLv3</a>
</div>

## Install

### Obtainium (Android)
[![Obtainium](https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Pasfutfut/conlangstudio)

Or grab the build from [Releases](https://github.com/Pasfutfut/conlangstudio/releases/latest).

## License

GPLv3 — see [LICENSE](LICENSE).



---
Conlang Studio — version autonome du site
==========================================

Ce dossier contient la version compilée COMPLÈTE de l'application :
  index.html          page d'entrée
  404.html            copie de secours pour les hébergeurs statiques (routes profondes)
  assets/             code JavaScript et styles compilés
  manifest.json       manifeste d'application web
  sw.js               service worker (cache hors ligne)
  icon.png            icône du site (favicon et application)
  sounds/             sons par défaut de l'interface
  examples/           langue d'exemple

Lancer le site sur votre machine
--------------------------------
1. Décompressez cette archive.
2. Dans le dossier, lancez un petit serveur local :
     python3 -m http.server 8080
   (ou : npx serve .)
3. Ouvrez http://localhost:8080 dans votre navigateur.

Mettre le site en ligne
-----------------------
Déposez tous les fichiers à la racine d'un hébergement statique (Netlify,
GitHub Pages, nginx, Apache...). L'application fonctionne sans serveur :
toutes vos données restent dans le navigateur de votre appareil.

Synchronisation Google (facultatif)
-----------------------------------
Le fichier google-config.json, à la racine du site, porte l'identifiant client
OAuth commun à tous les visiteurs. Sans lui, chacun peut saisir son propre
identifiant dans Réglages → Synchro Google. Dans les deux cas, l'adresse du
site doit être déclarée chez Google comme origine JavaScript autorisée, et
l'API Google Drive doit être activée dans le projet.

Notes
-----
- L'installation en application (icône sur l'écran d'accueil) et le cache
  hors ligne nécessitent HTTPS (ou localhost).
- Les données (leçons, dictionnaire, personnages, progrès) sont stockées dans
  le navigateur. Utilisez Réglages → Sauvegarde pour exporter un fichier JSON.
