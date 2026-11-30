# launchpad23.org

The Launchpad23 website, hosted free on GitHub Pages.

## How it's organized
- `_src/pages/` — the content of each page (plain HTML, with a short header for the title and description).
- `_src/layout.html` — the shared menu and footer used by every page.
- `_src/build.py` — wraps each page in the layout, and adds `?v=<hash>` to the site's CSS and JS links so browsers pick up changes immediately. After editing anything in `_src/`, run `python3 _src/build.py` and commit the results.
- `css/`, `js/`, `img/`, `files/` — styles, scripts, images and downloadable PDFs.
- `data/` — saved copies of the Examples Google Sheet, used only if the sheet can't be reached.

## The Examples page
`4fun.html` reads the Google Sheet **"Launchpad23 Website — Examples & Topics"** (in the Launchpad23 › Website folder in Drive) on every visit. Edit the sheet to add or change free resources and weekly topics; the sheet's first tab explains how.
- **Free Resources → "Section"**: Tools & Games (shown first) or Challenge Archive (default). The page order is Tools & Games, Challenge Archive, Weekly Topics. Every card picture sits in a 16:9 frame; other shapes are shown whole on a blurred copy of themselves.
- **Free Resources → "Show on"**: Website (or blank) shows the card here; Launch page shows it only in Tools & Games on the This Week at Launchpad23 page; Both shows it in both places.
- **Weekly Topics archive**: from Launch Year 2026–27 on, the archive also reads the **Wednesday Topics** tab of the Weekly Pages sheet. Every row with a date up to today appears, grouped by week, with its picture (hosts stay in the sheet but aren't shown); a row with a Button link becomes a clickable card. Older years still come from the Examples sheet's Weekly Topics tab (names only). Saved copies: `data/weekly-topics.json`, `data/wednesday-topics.json`.

## Unlisted pages
`archive/` pages are kept for reference but are not linked from the menu and ask search engines not to index them.

## Ghana program page and Connect page
`ghana/index.html` (Tuesday public speaking) and `launch/index.html` (Wednesday: This Week at Launchpad23) are the same file: the page shows the right sessions based on its folder name, so after changing one, copy it over the other. `ghana/index.html` is a stand-alone page for the Ghana program (not in the menu, not indexed). It reads the Google Sheet **"Launchpad23 Weekly Pages – Website Content"** (Launchpad23 › Ghana Program Page in Drive) on every visit: quotes for the spinner, this week's club details, games and archives. Pictures go in `ghana/images/`. It does not use `_src/` or the build script.

## Wednesday page (This Week at Launchpad23)
`launch/` shows, top to bottom: the title card, **Convene** (10x10 warm-up card and Announcements), **Consider** (this week's topics, 16:9 pictures), **Connect** (the clubs), and the **Launch Debrief** (one exit ticket button per topic, plus a final thought from Emerson). The 10x10 board is at `launch/#/10x10`. The old `connect/` address forwards to `launch/` (keeping any `#/...` part).
**Wednesday Topics keeps every week:** add next week's rows with their Date (don't delete old ones). The page shows only the rows with the latest date (plus any undated row); older rows feed the Examples page archive. Type No in Show to hide a row everywhere. **Tools & Games** shows Free Resources rows (Examples sheet) whose Show on is Launch page or Both.
Everything comes from the sheet **"Launchpad23 Weekly Pages – Website Content"** (it used to be called the Ghana Program Page sheet; the page finds it by its ID, so the name can change). Wednesday tabs: Wednesday Settings, Announcements, Wednesday Topics, 10x10 This Week, 10x10 Topic Bank, 10x10 Log, 10x10 Facts. The sheet's time zone is Eastern.
The two forms (10x10 fact form, exit ticket) were built once by an Apps Script in Drive › Launchpad23 › Wednesday Page: 10x10 and Exit Ticket. The page fills in the topic and team with pre-filled links, so the forms never need weekly edits. Exit ticket answers go to a separate private sheet in that folder. Original images live in its "Wednesday Page Images (upload here)" subfolder; web copies are in `ghana/images/`.

## SUMMIT planner
`summit/index.html` is a stand-alone project planner (not in the menu, noindex) at `/summit/`. Everything is in the one file: the eight stages, their questions, example answers, and quotations are in the `STAGES` list near the top of the script. Students' plans save only in their own browser (localStorage), and they can download a `.json` copy to reopen later, or print / save as PDF. The stage pictures are drawn in code (`SKIES` and `strip()`); to use a real image instead, replace a stage's `<svg>` with an `<img>` (4:1). Header: `summit/images/header.jpg` (3:1).

## Secret23
`secret23.html` (built from `_src/pages/secret23.html`) with `js/secret23.js`. Twenty clue pictures in `img/secret23/`; one guess per clue, a missed clue stays locked until the player presses Reveal; progress saves in the player's browser. Answers are stored as SHA-256 hashes (with accepted alternative spellings) so they can't be read from the page code; the final answer is THE FUTURE NEEDS YOU NOW (row = fireflies, column = sky objects, in a 5x5 square with I/J together). The old static version stays at `archive/secret23`.

## Art Attack (Convene warm-up)
`launch/#/artattack` (teacher answer sheet: `launch/#/artattack/preview`). 20 public-domain paintings; students match each one's title (original language, no translations) and artist. +1 right, −1 per wrong try, −1 per blank at lock-in/time-up, −1 per full minute. Each student picks Internet or Unplugged before starting; two scoreboards. The reveal shows artist, date, museum, a "meanwhile" event and the first-try % for each painting. Settings in **Wednesday Settings**: Show Art Attack, Art Attack minutes (default 5), Art Attack round start, and optionally Art Attack image (default art-attack.jpg), Art Attack score form and Art Attack scores tab (default: the Atomic Geography form and tab; rows are tagged `MM <round start>|I or U|first tries`). Pictures load from Wikimedia Commons (one from the Met), with backups; painting data is the `MM` list in `launch/index.html`.

## Atomic Geography (Convene warm-up)
`launch/#/atomic`. Settings live in **Wednesday Settings** (Show Atomic Geography, minutes, round start, image, score form). The page checks answers itself (answer key embedded in `launch/index.html`; source list in `data/atomic-geography/`) and posts each student's score to the "Atomic Geography: score" Google Form, whose responses land in the **Atomic Geography Scores** tab; the scoreboard reads that tab. How to run it: the sheet's **Atomic Geography How to Run It** tab.
