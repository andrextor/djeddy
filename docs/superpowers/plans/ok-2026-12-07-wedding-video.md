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

## Revision 1: "Bodas" section (approved 2026-12-07)

Spec: see "Revision 1" in the spec. Tasks 1–3 above are committed (`e63f6e2`, `d98bf2d`, `dd1db3f`), and task 4 is `8538512`. The release commit is redone at the end.

Blocked until Iván re-sends the two short clips to `src/assets/`.

5. **`revert: 3-column desktop grid with more-clips bar`.** `git revert dd1db3f`: Videos is back to the 0.5.0 grid.
6. **`feat(videos): reusable section with height-capped cards`.**
   - `src/components/Videos.astro`:
     - props `id`, `index`, `label`, `title`, optional `moreClipsUrl`;
     - the facade script binds each button once (`data-bound`);
     - in the 1024–1439 px range, columns are capped at `calc((100svh - 280px) * 9 / 16)`.
   - `src/pages/index.astro`: pass the Videos props.
   - Check:
     - the page is unchanged at 390 px;
     - at 1280 × 800 a card is ≤ 520 px tall.
7. **`feat(weddings): Bodas section with three clips`.**
   - Encode the two short clips into `public/videos/dj-eddy-boda-microfono.mp4` and `dj-eddy-boda-palabras.mp4`, and add their posters to `src/assets/`.
   - `src/data/site.ts`:
     - add `weddingVideos` (3 entries) to the type and the data;
     - move the 0:52 clip there with the title "Primer baile y pista llena".
   - `src/lib/seo.ts`: emit `VideoObject`s for `weddingVideos` too. `src/lib/lib.test.ts`: add `weddingVideos` to the fixture and assert that it is in the graph.
   - `src/pages/index.astro`: a second `<Videos>` with `id="bodas"`, `index="02"`, label "Bodas", title "Tu boda, con la pista llena", and no `moreClipsUrl`.
   - `Services.astro` 02 → 03, `Process.astro` 03 → 04, `Testimonials.astro` 04 → 05, and `contactIndex` becomes 05/06.
   - `src/components/Header.astro`: add `{ href: '#bodas', label: 'Bodas' }`.
   - Delete the zip.
   - Check:
     - JSON-LD has 8 `VideoObject`s;
     - there is no `<video>` or `<iframe>` before a tap;
     - the h2 order is unchanged;
     - at 390 px the Bodas row swipes and the 4-link menu works;
     - at 1280 × 800 and 1455 × 800 no card is covered by the header;
     - clicking a card starts exactly one player.
8. **`chore(release): 0.6.0`.** Reset the previous release commit, then:
   - `CHANGELOG.md` `Added`: the Bodas section with three clips and the nav link.
   - `Changed`: video cards capped to the screen height on laptops.

### Deviations (2026-12-07)

- Task 6 caps the ≥ 1440 px columns as well (`calc((100svh - 280px) * 9 / 16)`). On a wide but short screen (1920 × 713) the 5-column cards were 333 × 592. They are now 244 × 433.
- Task 7 is split. **7a** (now): the Bodas section, nav and renumbering, with the 0:52 clip. **7b** (when Iván re-sends the clips): encode the two short clips and add them to `weddingVideos`. Then the zip is deleted and the release runs.
- 7b is done, with the titles and file names from spec revision 2. Follow-ups: the quote block (approved by Iván 2026-12-07), the section gap, and the swipe hint. The old release commit was dropped from the unpushed branch, and task 8 is the only release.
