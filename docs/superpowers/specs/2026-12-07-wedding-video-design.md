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

## Revision 1: a "Bodas" section (2026-12-07)

Replaces decisions 1, 2, 3, 6 and 7 above, and the out-of-scope line about the two short clips.

**Why.** Decision 7 put 6 cards in 3 columns at every desktop width. On Iván's laptop (about 1455 × 800 px of viewport) a 344 × 611 card fills the screen and the header covers it, the same problem as on 2026-11-24. Iván also does not want to pack every clip into one section ("para no juntar ese poco ahí"). Weddings are the first service, so they get their own section.

### Decisions

1. **All three wedding clips go on the page,** in a new section after Videos:

   | Order | Clip | Title (proposed) | Length |
   |---|---|---|---|
   | 1 | `dj-eddy-celebracion-de-boda.mp4` (already encoded) | Primer baile y pista llena | 0:52 |
   | 2 | `dj-eddy-boda-microfono.mp4` (from `… 1.40.58 PM`) | Con los novios en el micrófono | 0:16 |
   | 3 | `dj-eddy-boda-palabras.mp4` (from `… 1.41.10 PM`) | Palabras para los novios | 0:17 |

   Same encode settings. Each poster is one frame chosen when encoding (Eddy or the couple, no faces in close-up of guests). Iván re-sends the two short sources: the zip and the scratch copies were deleted after the first encode.
2. **Section "Bodas".** `SectionHeading` index `02`, label "Bodas", title **"Tu boda, con la pista llena"**, `id="bodas"`. The sections after it shift by one: Eventos 03, Cómo trabajo 04, Testimonios 05 (hidden while empty), Contacto 05/06.
3. **Navigation:** Videos · **Bodas** · Eventos · Contacto (desktop links and the mobile menu share one list).
4. **Videos section goes back to 0.5.0:** the 5 earlier clips in their old order, 5 columns with the "Más clips" bar at ≥ 1440 px. The wedding clip leaves this section.
5. **One component, two instances.** `Videos.astro` takes `id`, `index`, `label`, `title` and an optional `moreClipsUrl` (Bodas has no "Más clips" card). The facade script binds each button once (`data-bound`), because the inline script now appears twice on the page.
6. **Data.** `site.ts` gets `weddingVideos: readonly Video[]` next to `videos`. JSON-LD emits a `VideoObject` for both lists: 8 in total. The `buildJsonLd` test fixture adds `weddingVideos`.
7. **Desktop size: a card never fills the screen.** In the 3-column range (1024–1439 px) each column is at most `calc((100svh - 280px) * 9 / 16)` wide, so a card is at most `100svh - 280px` tall: 520 px on an 800 px tall screen, with the header and some page visible around it. At ≥ 1440 px both sections use 5 columns of about 240 × 430 px, so Bodas shows 3 cards of the same size as Videos, aligned left under the heading.

### Mobile (revision)

At 390 px:

- Bodas is a swipe row like Videos: 240 px cards, the next one peeking in, the "Desliza →" hint.
- The mobile menu lists 4 links, each ≥ 44 px tall.
- The three clips play inline with sound after a tap; only one plays at a time across both sections.

### Alternatives rejected (revision)

- **Two groups inside one Videos section.** Iván: too much in one place.
- **6 columns at ≥ 1440 px.** Not needed once weddings leave the section.
- **Tabs by event type.** Still too little material, and they need JavaScript.

## Revision 2: what shipped (2026-12-07)

- **Titles** follow what each clip shows: "Primer baile de los novios" (0:52), "En el micrófono con los novios" (0:16, `dj-eddy-boda-microfono.mp4`), "Todos a la pista" (0:17, `dj-eddy-boda-pista.mp4`, which replaces the proposed `…-palabras`). Measured sizes: 5.8, 2.8 and 3.1 MB.
- **Quote block.** Iván found the 2 empty columns to the right of the 3 wedding cards ugly. The Bodas section ends with a card that says "¿Tu boda es la próxima?", a short line, and a "Cotiza tu boda" WhatsApp button whose message is prefilled with "Tipo: Boda". `QuoteButton` gains an optional `eventType`.
  - ≥ 1440 px: it spans 2 columns at card height (≈ 504 × 426 at 1455 × 800).
  - 1024–1439 px: it is a full-width row under the cards.
  - 390 px: it is the last card of the swipe row, like "Más clips" in Videos.
- **Spacing.** Stacked video sections share one 128 px gap (`.videos ~ .videos`; `+` does not match, because each section's inline script sits between them). At 390 px the "Desliza →" hint stays on one line.
