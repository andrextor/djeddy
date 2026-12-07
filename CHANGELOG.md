# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.0] - 2026-12-07

### Added

- **A "Bodas" section with three wedding clips:** the first dance, DJ Eddy on the mic with the couple, and the guests on the dance floor. It ends with a "Cotiza tu boda" button that opens WhatsApp with the event type filled in.
- **"Bodas" in the menu**, between Videos and Eventos.

### Changed

- **Video cards fit the screen on laptops:** a card is never taller than the screen minus the header, so the header no longer covers it.

## [0.5.0] - 2026-11-24

### Added

- **Two clips from a live event:** Eddy in the booth and on the mic, with the guests and the plaza lit up at night.

### Changed

- **The videos section is now titled "Presentes en tus grandes eventos".**
- **Smaller video cards on computers:** five in a row on wide screens, with "Más clips" as a gold bar underneath, and three columns on laptops. Each card fits on screen without the header covering it.

## [0.4.0] - 2026-10-08

### Added

- **Floating "Conecta" dock** with Instagram, TikTok, YouTube, Facebook and WhatsApp: a side tab on desktop, a bar at the bottom on phones. It replaces the single WhatsApp button.
- **"Creado por Landak Studio"** credit in the footer.

### Changed

- **Less text, more action:** the page is about 20 % shorter on phones.
- **"Cómo trabajo"** is now four icon tiles, three short steps and a WhatsApp button.
- **Contact** is a single panel: one WhatsApp button, with the number, email and Instagram as small links.
- **Events:** weddings and private parties share one card with a photo, and every card has a one-line description.
- **Section titles** are smaller on desktop, without the side texts.

### Removed

- **The questions section.** Its answers were already on the page.

## [0.3.0] - 2026-10-08

### Added

- **Two new vertical videos:** Eddy's own presentation ("Haz que tu evento se sienta diferente") and a brand activation in Cali. They lead the video section and load only when tapped (4.1 MB and 7.6 MB).

### Changed

- **Videos come first,** right after the hero, and the menu starts with "Videos".
- **Desktop video grid:** three clips plus the "Más clips" card fill one row from 1280 px (two per row from 1024 px).

### Removed

- The low-quality "En vivo en un evento" clip, replaced by the two new videos.

## [0.2.0] - 2026-10-08

### Added

- **Weddings** as a fourth event type, with "DJ para bodas" in the page keywords.
- **Quote links on every event card:** each one opens WhatsApp with a message ready to fill in (event type, date, city, guests). The other WhatsApp buttons use the same template.
- **"Cómo trabajo" section:** what is included and the three steps to book.
- **Questions section** with five answers about travel, equipment, music, song requests and booking, also published as `FAQPage` structured data.
- **Stats strip and testimonials section,** both hidden until Eddy's real figures and quotes are added (see `docs/07`).

### Changed

- **Hero headline** now says "DJ en Cali para bodas y eventos", and the intro is shorter so the button and photo fit on the first phone screen.
- **Videos** are shown as vertical 9:16 cards with the live-event clip first; any number of clips is supported.
- **Section order** puts event types before videos, and the menu gains "Preguntas".

## [0.1.0] - 2026-10-08

### Added

- **One-page landing for DJ Eddy**, mobile first: hero with booking call to action, scrolling marquee, video section (YouTube and self-hosted clips that load on tap), services (private parties, brands, corporate events), contact card, footer with social links, and a floating WhatsApp button.
- **SEO foundation:** title and meta description built on local keywords, canonical and Open Graph tags, JSON-LD for the business and its videos, `sitemap-index.xml` and `robots.txt`, all on the production domain.
- **Fast and accessible:** static output with inlined styles, self-hosted fonts, optimized images, WCAG 2.2 AA contrast, keyboard focus everywhere and no animation when reduced motion is requested.
- **Security headers** on Vercel, including a Content Security Policy and long-lived caching for hashed assets.
- **Release gate:** `pnpm build:release` refuses to publish while placeholder or sample client data remains.

### Changed

- **The color palette is defined in two layers** (raw values → named roles) with a documented contrast table. Gold hairline borders now use three opacity steps instead of seven, a change too small to see.
