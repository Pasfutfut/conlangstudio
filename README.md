<p align="center">
  <img src="icon.png" alt="conlang logo" width="150">
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Pasfutfut/conlangstudio?style=for-the-badge" alt="Release">
  <img src="https://img.shields.io/github/license/Pasfutfut/conlangstudio?style=for-the-badge" alt="License">
  <a href="https://liberapay.com/kolito/donate">
    <img src="https://img.shields.io/badge/Liberapay-F6C915?style=for-the-badge&logo=liberapay&logoColor=black" alt="Liberapay">
  </a>
</p>

<p align="center">
  <strong>An open source conlang creation website</strong>
</p>

# Conlang Studio

A site and downloadable build for working on constructed languages: lessons, grammar, TTS pronunciation, quests, and optional encrypted Google sync.

## What's in it

- **Learn & Grammar**: course notes, word/root/letter entries, and an FAQ.
- **Audio & TTS**: custom TTS pronunciation overrides, per-sound volume/mute controls, and `.consound` packs.
- **Quests**: quest pages with completion dates and searchable conditions.
- **Profiles & Sync**: stats, profile cards, and optional Google sync with client-side encryption.
- **Exports**: `.conlang`, `.conprofile`, `.conbackup`, `.consound`, `.conchar`, `.contheme`, `.conquest`, and `.contrans`.

<i>This description is AI generated and will be modified in future</i>

## Install

### WebApp

<a href="https://studio.conlang.workers.dev/">
  <img src="https://img.shields.io/badge/Web_App-Open-0F172A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Web App">
</a>

Open the link above to use Conlang Studio directly in your browser. Data is stored locally in your device unless you enable Google Sync.

### ZIP

<a href="https://github.com/Pasfutfut/conlangstudio/archive/refs/heads/main.zip">
  <img src="https://img.shields.io/badge/Download-.ZIP-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="Download ZIP">
</a>

Standalone build archive containing the compiled app:

- `index.html` — entry page
- `404.html` — fallback copy for static hosts (deep routes)
- `assets/` — compiled JavaScript and styles
- `manifest.json` — web app manifest
- `sw.js` — service worker (offline cache)
- `icon.png` — site and app icon
- `sounds/` — default UI sounds
- `examples/` — example language

#### Run locally

1. Extract the archive.
2. Start a local server inside the folder:

   ```bash
   python3 -m http.server 8080
   ```

   (or `npx serve .`)
3. Open `http://localhost:8080` in your browser.

#### Self-host

Upload all files to the root of any static host (Netlify, GitHub Pages, nginx, Apache, etc.). No backend is required; all data stays in the user's browser.

## Support

<a href="https://liberapay.com/kolito/donate"><img src="https://img.shields.io/badge/Liberapay-F6C915?style=for-the-badge&logo=liberapay&logoColor=black" alt="Liberapay"></a>

## Credits

- Site logo by [Magnific](https://www.flaticon.com/fr/auteurs/magnific) on [Flaticon](https://www.flaticon.com)
- Sounds from [La Sonothèque](https://lasonotheque.org/)

## License

GPLv3 — see [LICENSE](LICENSE).
