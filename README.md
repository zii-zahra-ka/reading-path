# Reading Path

**Live app: https://zii-zahra-ka.github.io/reading-path/**

A personal, installable web app (PWA) for reading British and Irish literature period by period, from the age of Shakespeare to today, using Persian translations. The app's interface and content are in Persian.

## Features

- **Six periods**, from the English Renaissance to the present, each with a narrative overview, an explanation of the period's name and boundaries, key events in Britain, the world and Iran, a glossary and companion books.
- **81 authors** with full biographies and **217 works**, each with notes on context, what to look for while reading, recommended Persian translations, adaptations and connections to other works.
- **Personal reading plan:** pick 4–5 books per period and prioritise the reading order.
- **Reading journal:** log reading sessions (time, place, pages), answer four reflection questions after each book, keep quotes and character lists, and see statistics and charts. Dates use the Persian (Solar Hijri) calendar.
- **Installable and offline:** add it to your phone's home screen; it works without an internet connection after the first visit.

## Install on a phone

- **Android (Chrome):** open the site and tap the install button at the top of the page.
- **iPhone (Safari):** tap Share → Add to Home Screen.

## Privacy

Reading data (picks, notes, sessions) is stored only on the device, in the browser's local storage. Nothing is sent to a server. Use the backup feature in the journal to move data between devices.

## Project structure

| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript, no build step |
| `england.json` | Periods, authors, works and translations |
| `portraits-england.json` | Author portraits, embedded as data URIs |
| `countries.json` | List of literatures (more planned) |
| `img/` | Period paintings |
| `sw.js`, `manifest.json`, icons | PWA: offline cache and installation |

After changing any file, bump `VERSION` in `sw.js` so installed copies pick up the update.

## Credits and license

- Code: [MIT](LICENSE).
- Images: Wikimedia Commons, under their own licenses (public domain, CC0, CC BY, CC BY-SA). See [CREDITS.md](CREDITS.md).
- Fonts: Vazirmatn, Markazi Text and Cormorant Garamond via Google Fonts (SIL Open Font License).
- Built with the help of Claude (Anthropic).
