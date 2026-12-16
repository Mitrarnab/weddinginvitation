# Tanmay & Poulomi Wedding Invitation

A responsive, bilingual Bengali wedding invitation with event details, a live countdown, calendar download, sharing, and optional background music.

**Live demo:** [tanmaypoulomiweddinginvitation.vercel.app](https://tanmaypoulomiweddinginvitation.vercel.app/)

The Vercel link is reachable, but currently serves an older published build. Changes in this repository will appear in the live demo after they are deployed.

## Screenshots

| Invitation cover | Wedding functions |
| --- | --- |
| ![The wedding invitation cover](screenshots/invitation-cover.png) | ![Wedding functions and dress codes](screenshots/wedding-functions.png) |

### Wedding-themed footer

![Centered footer with creator credit and GitHub project link](screenshots/footer.png)

## Features

- English and Bengali content with matching language and accessibility labels.
- Wedding and reception dates, venue information, and Google Maps directions.
- Live countdown to the reception.
- Downloadable calendar event.
- Native sharing where supported, with a copy-link fallback.
- Optional YouTube background music and a celebratory blessings animation.
- Responsive layout and semantic page landmarks.

## Technologies

- **HTML5** provides the semantic page structure, metadata, event dates, and content.
- **Tailwind CSS** is loaded from its CDN for responsive layout and utility styling; custom CSS adds the invitation theme, gradients, and animations.
- **Vanilla JavaScript** powers bilingual content, the countdown, calendar generation, sharing, music controls, and interactive effects.
- **Google Fonts** supplies Roboto, Playfair Display, Tiro Bangla, and Noto Sans Bengali.
- **YouTube IFrame Player API** provides optional background music.
- **Vercel** hosts the linked live demo.

## Run locally

This is a static site and has no build step or package installation. From the repository root, start a local HTTP server:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). An internet connection is needed for Tailwind CSS, web fonts, and YouTube music.

## Project files

- `index.html` — invitation markup, styling, translations, and client-side behavior.
- `pic.avif` — hero image.
- `favicon.jpg` — site favicon.
- `screenshots/` — README preview images.
