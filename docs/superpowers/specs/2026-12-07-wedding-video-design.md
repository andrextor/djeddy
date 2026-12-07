# Wedding video: design

Follows [`2026-11-24-event-videos-design.md`](2026-11-24-event-videos-design.md).

## Problem

Eddy sent three clips from one wedding (WhatsApp, recorded 2026-12-01). Iván asked whether to add them to the videos section, or to split the section by event type now that there is more material.

| Source (zip in `src/assets/`) | Length | Size | What it shows |
|---|---|---|---|
| `WhatsApp Video … 1.40.58 PM.mp4` | 0:16 | 3.8 MB | "POV" title, guests, Eddy on the mic with the bride, the booth lights. |
| `WhatsApp Video … 1.41.10 PM.mp4` | 0:17 | 3.9 MB | The bride seated, Eddy on the mic, flowers, the booth lights. |
| `WhatsApp Video … 1.41.12 PM.mp4` | 0:52 | 10.7 MB | The "DJ Eddy · Celebración de boda" title, the dance floor, the first dance with cold sparklers, Eddy at the decks, the guests. |

All three are vertical 480×864, the same as the November clips.

## Decision

1. **Add one clip, not three.** Only the 0:52 clip goes on the page. It already covers what the two short ones show (the bride, Eddy on the mic, the booth). The short ones would add two cards and repeat the same shots.
2. **Do not split the section by event type yet.** With this clip the page has 6 videos: 2 general, 2 parties, 1 wedding, 1 brand activation. Tabs with 1–2 clips each look empty and need client-side JavaScript. Revisit when each service in `services.json` (bodas y fiestas privadas, activaciones de marca, eventos corporativos y al aire libre) has about 3 clips. Use those same names for the tabs then, since they match searches like "DJ para bodas en Cali".
3. **Order.** Weddings are the first service, so the wedding clip goes second:
   1. Presentación
   2. **Celebración de boda (new)**
   3. Evento en vivo 1
   4. Evento en vivo 2
   5. Activación de marca
   6. Háblame Carangano
4. **Web encode** in `public/videos/dj-eddy-celebracion-de-boda.mp4`. The settings are the same as in the November spec: H.264 High, yuv420p, CRF 26, AAC 128 k, `+faststart`, native 480×864. Measured size: **5.8 MB**. It stays behind the tap facade, so 0 bytes load before a tap.
5. **Poster.** `src/assets/dj-eddy-celebracion-de-boda-poster.jpg`, the frame at 17 s: the first dance under the flowers with cold sparklers, the couple seen from afar.
6. **Data.** One `FileVideo` in `site.ts`: title "Celebración de boda", `duration: '0:52'`, `uploadDate: '2026-12-07'`. JSON-LD then emits 6 `VideoObject`s.
7. **Desktop grid.** With 6 videos the current ≥ 1440 px rule (5 columns) leaves one card alone on a second row. The 1024–1439 px rule (3 columns, "Más clips" as a cell) leaves "Más clips" alone on a third row. The new rule for **every width ≥ 1024 px**:
   - 3 columns, grid capped at 1080 px (2 full rows of 3);
   - "Más clips" becomes the 128 px gold bar under the grid (the style the ≥ 1440 px rule has today).

   Cards stay ≤ 344 × 611 px, the size Iván approved on 2026-11-24, so a card still fits a laptop screen below the header. The `@media (min-width: 1440px)` block is removed.

## Alternatives rejected

- **All three clips.** The two short ones repeat the long one and push the grid to 8.
- **Tabs or filters by event type now.** There is too little material per type, and they need JavaScript on the phone.
- **A separate "Bodas" section.** It adds a section and a nav item for one clip.
- **6 columns at ≥ 1440 px.** Cards would be about 195 px wide. The November review already found 205 px cramped (captions wrap to 4 lines).

## Constraints

- No new dependency. ffmpeg is used locally only.
- CSP is unchanged.
- The couple and the guests appear in the clip. This assumes Eddy has their OK, as with the venue sign in November. Flag it to him.
- The zip and the raw files are not committed. The zip is deleted after the encode, as Iván asked.

## Mobile

At 390 px:

- The swipe row is unchanged (240 px cards). It now holds 6 videos plus "Más clips".
- The new clip plays inline (`playsinline`) with sound after a tap.
- The desktop grid change does not touch the base (mobile) styles.

## Out of scope

- The two short clips (they can go on Instagram).
- Tabs by event type (see decision 2).
- Higher-resolution masters from Eddy.
