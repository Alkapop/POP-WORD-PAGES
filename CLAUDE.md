# POP·WORD-PAGES — craft guide for every session

This repo is the **live GitHub Pages site** (served from `master`). It is a *copy* of `app/` in
**Alkapop/POP-WORD**, made by gate G4. Never hand-edit files here: change `POP-WORD/app/` (or the
build in `POP-WORD/build/`), run the gates, then copy. Only `.git`, `LICENSE`, `README.md`,
`.nojekyll` and this `CLAUDE.md` live here alone.

The aesthetic is **"illuminated manuscript meets modern editorial"**: candlelit parchment-dark
pages, gold leaf, serif type, generous measure, quiet motion. Keep it.

---

## 1. Design & Typography DNA

### Colour palette (`css/style.css`)
Tokens are defined per theme on `body[data-theme="dark"]` / `body[data-theme="light"]`.
**Components use tokens only — never raw hex.** A new colour means a new token in *both* themes.

| Token | Dark | Light | Role |
|---|---|---|---|
| `--bg` | `#16130f` | `#f4edde` | page |
| `--bg-raised` | `#1e1a14` | `#faf5e9` | cards, scripture frame, panels |
| `--bg-inset` | `#120f0c` | `#ece3cf` | wells, inputs |
| `--ink` | `#e9dfcc` | `#322a1e` | body text |
| `--ink-soft` | `#b3a58a` | `#6d5f47` | secondary text |
| `--ink-faint` | `#77694f` | `#9c8c6d` | meta, counts |
| `--gold` | `#c9a45c` | `#9a7328` | accent, icons, labels, verse numbers |
| `--gold-bright` | `#e8c987` | `#7c5a1b` | headings in blocks, Hebrew/Greek |
| `--gold-dim` | `rgba(201,164,92,.28)` | `rgba(154,115,40,.30)` | pill borders |
| `--ember` | `#d4764a` | `#b05528` | warning / fire accent |
| `--leaf` | `#8fae7a` | `#5c7a45` | done / read state |
| `--hairline` | `rgba(201,164,92,.16)` | `rgba(120,92,40,.22)` | 1px rules and borders |
| `--card-shadow` | `0 18px 50px -18px rgba(0,0,0,.75)` | `0 16px 40px -20px rgba(90,70,30,.45)` | depth |
| `--glow` | `0 0 34px rgba(201,164,92,.10)` | `none` | soft halo |
| `--scrim` | `rgba(10,8,5,.62)` | `rgba(60,48,28,.35)` | behind the lexicon panel |

- `theme-color` meta is `#16130f`; the favicon is the gold four-point star (`#c9a45c`).
- Hover/open tints are mixed from gold: `color-mix(in srgb, var(--gold) 8%, transparent)`.
- Atmosphere: `body::before` = candlelight radial vignette, `body::after` = SVG grain at 5% opacity.
  Both `position: fixed; pointer-events: none`.
- Theme-dependent SVG backgrounds (`--ico-scroll`, `--ico-hands`) are tokens too, with the stroke colour
  baked in per theme.

### Font stacks — system faces only (the app is fully offline: no web fonts, no CDN)
```
--font-display: "Constantia", "Cambria", "Palatino Linotype", Georgia, serif;   /* titles, h3/h4, drop caps */
--font-body:    "Sitka Text", "Constantia", "Palatino Linotype", Georgia, serif;  /* reading text, verses */
--font-ui:      "Segoe UI", "Trebuchet MS", sans-serif;                          /* labels, meta, chips */
--font-hebrew:  "SBL Hebrew", "Ezra SIL", "David", "Frank Ruehl", "Times New Roman", serif;
```
- Body: `font-size: var(--size-body)` (1.075rem), `line-height: 1.72`; verses 1.75.
- UI labels: `--font-ui`, small (0.64–0.82rem), **uppercase with wide tracking** (0.2em–0.5em), in `--gold`.
- Display titles use `clamp()`: hero `clamp(2.6rem, 8vw, 5.2rem)`, journey `clamp(2.2rem, 6vw, 3.6rem)`,
  document `clamp(1.7rem, 5vw, 2.6rem)`.
- Hebrew is always `--font-hebrew` in `--gold-bright`, larger than the surrounding text (1.12em in chips,
  1.5rem in the lexicon row). Strong's ids are `--font-ui` pills (`border-radius: 999px`, `--gold-dim` border).
- Verse numbers (`.vnum`): `--font-ui`, 0.66em, bold, gold, superscript.

### Spacing, shape and motion
- **rem steps** in use: 0.2 · 0.3 · 0.35 · 0.4 · 0.45 · 0.5 · 0.55 · 0.6 · 0.7 · 0.8 · 0.9 · 1 · 1.2 · 1.4 · 1.6 · 2 · 3.
  The most common are 0.4 / 0.5 / 0.6 / 0.9 / 1rem. Reuse these; don't invent 0.63rem.
- Gutters scale with the viewport: `clamp(1rem, 4vw, 2.4rem)` (top bar, main view),
  `clamp(1rem, 4vw, 1.9rem)` (scripture frame).
- Reading measure: `--measure: 46rem`. Main view has `5rem` bottom padding (room for the footer).
- Radii: **4px** for cards/frames/verses, **999px** for pills and buttons, 50% for round nodes.
- Easing: `--ease-lux: cubic-bezier(0.22, 1, 0.36, 1)`; theme fades take 0.6s, hovers 0.25s.
- Rules: 1px `--hairline` lines, often flanking a small icon (`.diamond-rule`, `.hero-rule`).

### The Old Testament scroll
- **Home:** parchment between two rolls held by `position: sticky`; `js/scroll.js` only turns them
  (`--d` thickness, `--turn`, `--angle`). Don't move them by script, and don't give an ancestor
  `overflow: hidden` or `auto` (`body` uses `overflow-x: clip` so a locked page keeps them in place).
- **Chapters:** `#unroll` parts from the middle when an Old Testament document opens and closes when it
  is left; a tap, key or wheel finishes it. New Testament pages have none of this.
- Reduced motion: the scroll is simply open and nothing unrolls. Its tokens (`--parch…`, `--wood…`,
  `--roll…`, `--script`) exist in both themes.

### Responsive breakpoints
| Query | Use |
|---|---|
| `max-width: 640px` | phone: tighter frames, smaller scroll rod, OT frame inset |
| `max-width: 400px` | small phone tweaks |
| `min-width: 760px` | tablet/desktop: search & Go-to layers become centred dialogs (grip hidden) |
| `prefers-reduced-motion: reduce` | kill verse flash, scroll-rod and reveal animations |

Every layout must work from **360px to 1280px** with no horizontal scroll (G5 checks this).

### The A− A+ font-scaling system (`js/app.js`)
```js
var fontScale = parseFloat(lsGet('popword-font', '1'));
function applyFont() {
  document.documentElement.style.setProperty('--size-body', (1.075 * fontScale) + 'rem');
  lsSet('popword-font', String(fontScale));
}
// A+ : fontScale = Math.min(1.35, fontScale + 0.07)
// A− : fontScale = Math.max(0.8,  fontScale - 0.07)
```
- One knob: `--size-body` on `<html>`, a scale of **0.8–1.35** in **0.07** steps, persisted as `popword-font`.
- `body` reads `var(--size-body)`, so **anything sized in `em` scales** (verses, drop caps, `.vnum`,
  reading text). Chrome sized in `rem` (top bar, UI labels, pills) deliberately stays fixed.
- New reading content: size it in `em`. New chrome: `rem`. Never hard-code `px` font sizes.

### Theme
`popword-theme` (`dark` default) sets `data-theme` on `<body>`; `#btn-theme` toggles it.
Icons are inline SVG from `js/icons.js` (`POPIcons.get(name)`), class `.pw-ico`, `1em` square,
`stroke-width: 1.6`, coloured by `currentColor` — so they follow the theme.

---

## 2. Architecture & Coding Standards

### Source of truth and build
- Edit `POP-WORD/app/` (and `POP-WORD/build/`), never this repo.
- `node build/build-data.mjs` validates content and, through `build/emit-app.mjs`, writes:
  - `data/catalog.js`: the finished books, their titles and file versions;
  - `data/books/<id>/<key>.js`: one study per file;
  - `data/lexicon/*` and `data/conc/*`: Strong's and concordance shards;
  - `data/search/*`: search data;
  - the `?v=` hashes in `index.html`;
  - `sw.js`, built from `build/sw-template.js`.
- Never hand-edit anything generated.

### HTML (`index.html`)
- One semantic shell:
  - `header#topbar` (brand button and `.topbar-controls`);
  - `main#view` (`tabindex="-1"`; the router renders every page into it);
  - `aside#lexicon-panel` with `#lexicon-scrim`;
  - `footer#colophon`.
- Every control is a real `<button>` with a `title`, plus an `aria-label` where the button shows only an icon.
- All scripts are `defer`, in dependency order: data → icons/sound/music/songs → loader → scroll → render → nav → search → app.
- **Never load book data from `index.html`.** Pages fetch what they need through `js/loader.js` (`POPLoad`).
  A finished book appears automatically from the catalog.

### CSS (`css/style.css`)
- One stylesheet, organised in sections headed `/* ── Section ───── */`:
  Icon system · Top bar · Main view · Home · Book journey · Document reader · Lexicon panel ·
  Word study · Footer · Responsive · The Old Testament scroll · Search layer · Go-to picker · Music panel.
- Class names are short, flat and kebab-case, named for the thing they are:
  `.book-card`, `.station-node`, `.scripture-frame`, `.verse`, `.lex-row`, `.verse-of-fire`, `.titled-block`.
  No BEM, no utility classes, no preprocessors.
- State lives on attributes (`[data-theme]`, `#view[data-testament="OT"]`) or short state classes
  (`.open`, `.off`, `.flash`).
- New colours go into tokens; new sizes come from the rem steps above.

### JavaScript (`js/*.js`)
- Plain **ES5-style vanilla JS**: `var`, function declarations, `'…'` strings. No modules, no build step,
  no frameworks or libraries.
- **One IIFE per file, exposing one namespace:**
  - `window.POPLoad` (loader) and `POPRender` (render);
  - `POPIcons`, `POPSound`, `POPMusic` (the built-in score: play and stop only);
  - `POPSongs` (on/off, what plays, the reader's own songs and the music panel `#/music`);
  - `POPScroll` (the Old Testament scroll);
  - `POPSearch` and `POPNav`;
  - `POPStore`, `POPLexicon`, `POPGo` and `POPOverlay` (app).
- **Storage is always guarded.** Use `lsGet` / `lsSet` (try/catch), exposed as `POPStore`; storage may
  be missing on `file://` or in private mode. The keys are all prefixed `popword-`.
  The reader's songs are kept in IndexedDB (`popword-songs`) and are never uploaded.
- **Escape all text** before it goes into HTML: `esc()`, and `nl()` where line breaks must be kept
  (both in `render.js`).
- **Loading:**
  - data loads by inserting `<script>` tags (it works from `file://`);
  - each URL is fetched once and cached as a Promise;
  - a load gives up after a 30s timeout;
  - a failed load offers Retry.
- **The router** uses hash routes. A render token stops a slow load from painting over a newer page.

### GitHub Pages constraints
- **Static files only:**
  - no server code, no Node at runtime;
  - no CDN scripts or fonts;
  - nothing that needs a build step to run in the browser.
- Keep `.nojekyll`: it stops Jekyll ignoring files.
- Paths are relative, because the site is served under `/POP-WORD-PAGES/`.
- The service worker (`sw.js`) makes the app work offline. Regenerate it, never patch it.
- **Speed:**
  - data stays in small shards, loaded on demand;
  - check a change with `node build/perf-check.cjs <old app> app`;
  - don't add images beyond the icons.

---

## 3. Content & Lexicon Rules

The colophon on every page reads, exactly:

> “Sanctify them in your truth. Your word is truth.” — John 17:17

That is the standard for every word on the site.

### Scripture quotation
- **Double curly quotes “…” are only for exact World English Bible text.** Each quote is followed by its
  own reference: `(John 17:17)`, `(17:17)` or `(v. 17)`.
  - Split combined references into separate quotes, one per reference.
  - Quote only books that exist in `POP-WORD/sources/bible/`.
- **Single curly quotes ‘…’** are for everything else:
  - paraphrases and glosses;
  - English renderings of an original word (‘Translated here as ‘…’’);
  - questions put to the reader.
- No Greek or Hebrew inside “…”.
- Cited blocks follow the `.verse-of-fire` style: the verse in “…”, then a `cite` of `Book C:V · WEB`
  in uppercase UI type.
- Prayers and declarations are written in the first person and addressed to God. They end
  "In Jesus' name, Amen." `render.js` wraps them in “…”.

### Lexicon entries (five per chapter)
The shape, from `content/1kings/chapter-1.json`:
```json
{ "english": "reign", "hebrew": "מָלַךְ", "translit": "mâlak",
  "strongs": "H4427", "verses": "v. 5, 11, 13",
  "insight": "Strong's: “to reign; …” מָלַךְ (malak), from the Hebrew rule family: … it differs from its sibling מָשַׁל, to rule …" }
```
- **`hebrew` / `greek`:** a real word, correctly pointed or accented. **Look up every Strong's id before
  using it.** The verifier fills the lemma from the id, so a wrong id goes unnoticed.
- **`english`:** must appear word for word in the WEB verse, not as a gloss.
- **`insight`:**
  - opens with the Strong's definition;
  - names the **word family** (from `sources/word-families.json`);
  - says how this word differs from its siblings;
  - lands the meaning in the chapter's story.
- **Word-tagged verses:** tapping a word shows its family and every place it is tagged on the site.
  When a verse has two members of one family, tag them both and make the contrast the point.

### Tone
- **Reverent and direct.** Speak to the reader in the second person: 'Do you worship your own net?'
- **The truth of the truth:**
  - say what the text says;
  - give the strongest textual reading;
  - meet a hard passage with one honest sentence, neither softened nor dramatised.
- Every study lands in something the reader can do, declare or surrender this week. Trace it to Christ
  and the New Testament.
- **Never fabricate** a word, an id, a historical claim or a cross-reference.
- **The full specs:**
  - `POP-WORD/MASTER-FORMAT-PROMPT.md` for document structure and voice;
  - `POP-WORD/CLAUDE.md` for the verification gates G1–G5.

---

## 4. Mandatory Model-Switching Reminder Protocol (permanent)

**At the end of EVERY response**, judge the next logical step and print a clear banner naming the model
to use for it. Use exactly this form, as the last thing in the reply:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
▶ NEXT STEP: <one-line description>
▶ USE: /model <opusplan | sonnet | haiku>   (or: Claude Pro Web Chat)
▶ WHY: <one short reason>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

| Next step is… | Recommend |
|---|---|
| Starting a new page, designing new architecture, or solving a complex UI/state bug | `/model opusplan` |
| Implementing an approved plan, building standard layouts, writing responsive CSS/JS | `/model sonnet` |
| Adding scripture/lexicon entries, fixing typos, tweaking colours/spacing | `/model haiku` |
| Drafting or proofreading large blocks of theological/lexicon text | **Claude Pro Web Chat**, so API credits aren't wasted |

This rule applies to every response in every session, with no exceptions.
