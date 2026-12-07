# Wedding video: plan

Spec: [`specs/2026-12-07-wedding-video-design.md`](../specs/2026-12-07-wedding-video-design.md) · Branch: `feat/wedding-video` (from `main` at `b91fc77`) · Status: **approved 2026-12-07**

## How every task is checked

1. **`pnpm ci:check` passes.**
2. **390 px pass, then 1024, 1280 and 1440 px.**
3. **No `<video>` or `<iframe>` in `dist/index.html` before a tap.**

## Tasks

1. **`docs: wedding video spec and plan`.** Commits the spec and this plan, renamed to `ok-`.
2. **`feat(videos): add wedding clip`.**
   - Encode the 0:52 clip with the spec settings into `public/videos/dj-eddy-celebracion-de-boda.mp4`.
   - Extract the poster (frame at 17 s) into `src/assets/dj-eddy-celebracion-de-boda-poster.jpg`.
   - `src/data/site.ts`: one `FileVideo` entry in position 2.
   - Delete `src/assets/WhatsApp Unknown 2026-12-07 at 10.44.32 AM.zip`. It was never tracked.
   - Check:
     - `moov` comes before `mdat`;
     - the size is 5.8 MB ± 10 %;
     - JSON-LD has 6 `VideoObject`s;
     - at 390 px the swipe row shows the new card second and it plays after a tap.
3. **`fix(videos): 3-column desktop grid with more-clips bar`.**
   - `src/components/Videos.astro`:
     - the `.layout > .more` bar styles move into the `@media (min-width: 1024px)` block;
     - the `@media (min-width: 1440px)` block is removed.
   - Check:
     - at 390 px nothing changes;
     - at 1024, 1280 and 1440 px there are 2 full rows of 3, the gold bar spans the grid, and there is no horizontal scroll;
     - cards are ≤ 344 × 611 px.
4. **`chore(release): 0.6.0`.**
   - `CHANGELOG.md`:
     - `Added`: the wedding clip.
     - `Changed`: the desktop grid (3 columns with the "Más clips" bar at every desktop width).
   - `package.json`: version 0.6.0.
