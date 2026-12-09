# Mobile Filter Bar — Responsive Refactor Plan

Target file: [`abb-enhancer.user.js`](../abb-enhancer.user.js) — all styles live in the `CSS` template string ([line 300](../abb-enhancer.user.js:300)); the filter bar markup is built in `initListMode()` ([line 1792](../abb-enhancer.user.js:1792)).

---

## 1. Diagnosis

| Symptom | Root cause | Line |
| --- | --- | --- |
| Filter bar eats ~50% of a phone viewport | 11 controls in one `flex-wrap: wrap` row set; three of them carry `min-width` floors of 120–190px | [418–424](../abb-enhancer.user.js:418), [481](../abb-enhancer.user.js:481), [808](../abb-enhancer.user.js:808) |
| Lost space is **permanent** | `position: sticky; top: 8px` keeps the wrapped block pinned while scrolling | [418](../abb-enhancer.user.js:418) |
| Category / Date / Preset popovers clip or cover the screen | `width: 380px; max-height: 60vh; position: absolute` anchored to the summary | [490–495](../abb-enhancer.user.js:490) |
| iOS zooms the page on focus | `.abb-input { font-size: 13px }` — Safari zooms any input under 16px | [323–326](../abb-enhancer.user.js:323) |
| Fussy tap targets | `.abb-btn { height: 32px }`, checkbox `15px`, `gap: 8px` | [316](../abb-enhancer.user.js:316), [661](../abb-enhancer.user.js:661) |
| Sticky hover styles persist on touch | `:hover` rules ungated by `@media (hover: hover)` | [321](../abb-enhancer.user.js:321), [441](../abb-enhancer.user.js:441) |
| `backdrop-filter: blur(10px)` jank on low-end phones | Blur on a sticky element above a `content-visibility: auto` grid | [421](../abb-enhancer.user.js:421), [439](../abb-enhancer.user.js:439) |
| Page gutters waste width | `#abb-root { padding: 20px 24px }` | [311](../abb-enhancer.user.js:311) |

Related non-toolbar responsive gaps worth folding into the same pass: book-page two-column grid ([531](../abb-enhancer.user.js:531)), forum two-column table ([834](../abb-enhancer.user.js:834)), comment form fixed `320px` input ([585](../abb-enhancer.user.js:585)), theme popover fixed `340px` ([389](../abb-enhancer.user.js:389)), forum search popover `440px` ([883](../abb-enhancer.user.js:883)).

---

## 2. Pattern selection — which fix for which filter bar

| Filter bar shape | Best pattern | Why |
| --- | --- | --- |
| 1–3 controls, short labels | **Inline shrink + wrap only** | Nothing to hide; a drawer adds a tap for no gain |
| 4–6 controls, mostly single-choice (`select`) | **Horizontal scroll strip** with scroll-snap + edge fade | Uniform chip widths, one-handed reach, no modal state to manage |
| 5–8 controls with 2–3 daily drivers | **Progressive disclosure** — primary row + "More filters" `<details>` | Cheapest change, keeps everything in the document flow |
| 7+ controls, or any control with a large list / date range | **Bottom-sheet drawer** with Apply / Clear / result count | Only pattern that scales; native-picker ergonomics; state surfaced via badge |
| Many boolean facets (checkbox groups) | Drawer with grouped accordion sections | Needs vertical scroll room a popover can't give |
| Few enumerated facets (format, bitrate, sort) | Segmented chips, horizontally scrollable | One tap, visible current value, no overlay |
| Free-text search | **Always visible, never collapsed** | It is the highest-frequency action |

**This project = 11 controls, a 60-item category list, and a date range → bottom-sheet drawer on phones**, with a compact always-visible row (search + Filters button + count). Desktop keeps the current bar untouched.

---

## 3. Chosen architecture

```mermaid
flowchart TD
    A[Toolbar rendered] --> B{Container width of abb-root}
    B -->|wide| C[Desktop bar - current flex-wrap layout]
    B -->|tablet| D[Compact bar - search plus chip row plus More disclosure]
    B -->|phone| E[Compact bar - search plus Filters badge plus count]
    E --> F[Filters button opens bottom sheet]
    F --> G[Sheet body - stacked accordion sections - no absolute popovers]
    G --> H[Sticky sheet footer - Clear and Apply with live result count]
    H --> I[Apply runs existing refilter and closes sheet]
    E --> J[Toolbar no longer sticky on phone]
```

Key structural move: wrap the secondary controls in a single `<div class="abb-filters">` container. On desktop the container is `display: contents` so the existing flex layout is byte-for-byte unchanged. On phone it becomes the sheet body. Because the nodes stay inside `#abb-root`, every existing `root.querySelector` handle and event listener in `initListMode()` keeps working — no handler rewiring.

---

## 4. Breakpoint strategy

- **Container queries over viewport media queries.** `#abb-root` is capped at `max-width: 1240px`, so what matters is the toolbar's own width, not the device. Add `container-type: inline-size` to `#abb-root` and gate on `@container abb-root (max-width: 720px)` / `(max-width: 480px)`.
- Keep two tiers only — more tiers multiply the states to test:
  - `≤ 720px` — compact bar, reduced gutters, 40px controls, `More filters` disclosure.
  - `≤ 480px` — drawer mode, 44px controls, 16px input font, toolbar unstuck.
- Pair with capability queries rather than widths where the concern is input modality: `@media (hover: hover) and (pointer: fine)` for hover styling, `@media (prefers-reduced-motion: reduce)` for transitions, `@media (prefers-reduced-transparency: reduce)` to drop the blur.
- Wrap container-query rules in `@supports (container-type: inline-size)` and keep a viewport `@media` fallback for the critical rules (gutters, font size, control height) so an older browser degrades to "compact but usable".

---

## 5. Sticky-header trade-offs

| Option | Pros | Cons | Verdict |
| --- | --- | --- | --- |
| Keep sticky, full bar | Filters always reachable | Costs 30–50% of viewport on phone; grid barely scrollable | Reject |
| `position: static` on phone | Recovers all vertical space | Filters scroll away; infinite scroll makes "back to filters" a long scroll up | Acceptable fallback |
| Sticky **compact single row** only (search + Filters + count, ~48px) | ~10% cost, filters one tap away at all times | Needs the drawer to exist | **Recommended** |
| Shrink-on-scroll (full bar collapses after N px) | Elegant, keeps context | Extra scroll listener + layout thrash risk | Optional later |

Additional sticky notes: the drawer must be `position: fixed` with `max-height: 85dvh` (not `vh` — mobile browser chrome changes viewport height), `overscroll-behavior: contain` so scrolling the sheet body does not scroll the page behind it, and the sticky bar must be excluded from the sheet's stacking context (`z-index` sheet 400 > toolbar 5). Drop `backdrop-filter` under the phone breakpoint or when `prefers-reduced-transparency` is set.

---

## 6. Touch targets and mobile input ergonomics

- Control height 32px → **44px** on phone (`.abb-btn`, `.abb-input`, `summary`, `select`).
- Checkbox/radio visual size 15px → 20px, and give the label row `min-height: 44px` so the whole row is the hit area (the existing `.abb-multi-list label` is already a flex row — just raise padding).
- Keep ≥8px gaps between adjacent targets (WCAG 2.5.8 target spacing).
- `font-size: 16px` on all inputs/selects under 480px to stop iOS auto-zoom.
- `touch-action: manipulation` on controls to kill the double-tap-zoom delay.
- **Keep native `<select>`** on mobile — the OS picker beats any custom dropdown for touch. Do not convert selects to custom widgets.
- Ellipsis-truncate summary text (`text-overflow: ellipsis`) instead of `min-width: 190px`, so long values like "Category · 3 included − 2 excluded" don't force a wrap.

---

## 7. Accessibility

- Drawer = `role="dialog"` + `aria-modal="true"` + `aria-labelledby` pointing at its heading; add `inert` to `#abb-root > :not(.abb-sheet-wrap)` while open.
- Focus management: move focus to the sheet heading/close button on open, trap Tab inside, `Esc` closes, restore focus to the Filters button on close.
- Surface collapsed state: Filters button label carries an active-filter count (`Filters · 3`) and an `aria-label` listing what is active. The existing summary text ("Category · any") already communicates state — preserve it inside the sheet.
- Horizontal scroll strips need `tabindex="0"` + `role="group"` + `aria-label`, and arrow-key scrolling, so keyboard users can reach off-screen chips.
- Guard all `:hover` styling behind `@media (hover: hover)`; add `:focus-visible` rings (already present via `.abb-input:focus-visible`) to buttons and summaries too.
- Respect `prefers-reduced-motion` for the sheet slide-in and the search-expand transition.
- Sheet footer buttons must stay visible while the body scrolls, so Apply/Clear are never lost.

---

## 8. Step 0 — the viewport meta (blocks everything else)

A grep for `viewport` / `meta[name` in [`abb-enhancer.user.js`](../abb-enhancer.user.js) returns **zero hits**. ABB is served by a 2012-era SMF "Headline" theme, which ships no `<meta name="viewport">`. Without it a mobile browser uses a ~980px virtual viewport and scales the page down, so:

- `@media` and `@container` queries evaluate against **980px**, not the real device width — every breakpoint added later silently never fires.
- `100vw` in the existing popover clamps ([`:491`](../abb-enhancer.user.js:491), [`:883`](../abb-enhancer.user.js:883)) resolves to 980px, so those "mobile-safe" max-widths are no-ops.
- Text renders at a fraction of its intended size and users pinch-zoom to read.

Fix in the `document-start` block that already injects `#abb-style` ([`:917–923`](../abb-enhancer.user.js:917)):

```js
const vp = document.querySelector('meta[name="viewport"]');
if (vp) vp.content = 'width=device-width, initial-scale=1, viewport-fit=cover';
else document.head?.appendChild(Object.assign(document.createElement('meta'),
  { name: 'viewport', content: 'width=device-width, initial-scale=1, viewport-fit=cover' }));
```

Notes: `document.head` may be null at `document-start` — fall back to `documentElement`, or defer with a `DOMContentLoaded`-free `MutationObserver` already present at [`:290`](../abb-enhancer.user.js:290). Do **not** add `maximum-scale=1` or `user-scalable=no`: blocking pinch-zoom fails WCAG 1.4.4. `viewport-fit=cover` plus `env(safe-area-inset-*)` padding on `#abb-root` and the sheet handles notched devices.

Verify against the live DOM before writing any breakpoint CSS — if the site *does* ship a viewport meta, this step is a no-op but still worth keeping as a guard.

---

## 9. Site-wide responsive audit

Same root cause class as the toolbar: fixed pixel widths and multi-column grids that assume ≥700px. All line refs are in the `CSS` template string.

### 9.1 Shared chrome (every mode)

| Element | Line | Problem on phone | Fix |
| --- | --- | --- | --- |
| `#abb-root` padding | [311](../abb-enhancer.user.js:311) | 48px of 390px = 12% lost | `12px` gutters under 720px; add `env(safe-area-inset-*)` |
| `.abb-header` | [359](../abb-enhancer.user.js:359) | logo + 4 nav links + search + theme wrap to 3 rows | Collapse `.abb-nav` links into an overflow menu (or horizontal scroll strip) under 480px; keep logo + search + theme inline |
| `.abb-nav > a` | [367](../abb-enhancer.user.js:367) | ~28px tall targets | 44px min-height under 480px |
| `.abb-search .abb-input` open width `220px` | [375](../abb-enhancer.user.js:375) | competes with logo row | `width: min(220px, 60vw)`; or full-width second row |
| `.abb-pop` / `.abb-theme-pop` `width: 340px` | [328](../abb-enhancer.user.js:328), [389](../abb-enhancer.user.js:389) | no `max-width` on `.abb-pop`; 340px ≈ full width | `width: min(340px, calc(100vw - 24px))`, `max-height: 70dvh` |
| `.abb-swatches` 2 columns | [394](../abb-enhancer.user.js:394) | 11.5px labels truncate badly | 1 column under 420px, 44px row height |

### 9.2 Book page (`body.abb-book`)

| Element | Line | Problem | Fix |
| --- | --- | --- | --- |
| `.postContent` grid `250px minmax(0,1fr)` | [530](../abb-enhancer.user.js:530) | description squeezed to ~100px | `grid-template-columns: 1fr` under 720px; `.center` and `.abb-desc` both `grid-column: 1`; cover stays `max-width: 250px` centred |
| `.post` / `.commentZone` padding `28px 32px` | [508](../abb-enhancer.user.js:508) | 60px lost | `16px` under 720px |
| `.abb-torrent td:first-child { white-space: nowrap }` | [549](../abb-enhancer.user.js:549) | label column + `break-all` hash forces horizontal scroll | stack each row: `display: grid; grid-template-columns: 1fr` with label above value, or `table-layout: fixed` + allow wrap |
| `#commentform input[type="text"] { width: 320px }` | [585](../abb-enhancer.user.js:585) | overflows 390px − 60px padding | `width: 100%; max-width: 320px` |
| `#commentform textarea { max-width: 640px }` | [586](../abb-enhancer.user.js:586) | fine, but 13px font triggers iOS zoom | 16px font under 480px |
| `#commentform input[type="submit"] { height: 36px }` | [587](../abb-enhancer.user.js:587) | under target size | 44px under 480px |
| `.abb-dl` download pills | [347](../abb-enhancer.user.js:347) | ~32px tall, tightly gapped | 44px min-height + 10px gaps under 480px — these are the primary action on the page |
| `.postInfo a` chips, `line-height: 1.9` | [523](../abb-enhancer.user.js:523) | ~26px targets | 36–40px min-height under 480px |
| `.abb-trackers > summary` | [561](../abb-enhancer.user.js:561) | 10px padding, small | 44px min-height |
| `.commentList > li` flex row | [577](../abb-enhancer.user.js:577) | avatar + text squeezes | keep row but allow `flex-wrap` and shrink avatar under 420px |

### 9.3 Generic content page (`body.abb-content`, advanced search, donate, login)

| Element | Line | Problem | Fix |
| --- | --- | --- | --- |
| `.abb-page-card` padding `28px 32px` | [597](../abb-enhancer.user.js:597) | 60px lost | `16px` under 720px |
| `.abb-adv-row` flex (search + Go) | [649](../abb-enhancer.user.js:649) | Go button squeezed | keep row (input already `min-width: 0`); verify at 320px |
| `.abb-chip-check { height: 32px }` | [656](../abb-enhancer.user.js:656) | small facet targets | 44px under 480px |
| `input[type="checkbox"] { width: 15px }` | [661](../abb-enhancer.user.js:661) | tiny hit target | 20px visual + 44px label row |
| `ul.columns { minmax(200px,1fr) }` | [674](../abb-enhancer.user.js:674) | 200px min is fine at 320px | no change; confirm 1 column |
| `.abb-wallets { minmax(300px,1fr) }` | [631](../abb-enhancer.user.js:631) | 300px min + 16px padding overflows 320px | `minmax(min(100%, 300px), 1fr)` — same trick already used for `#abb-grid` at [432](../abb-enhancer.user.js:432) |
| `.abb-adv-section > summary` | [663](../abb-enhancer.user.js:663) | 12px padding | 44px min-height |

### 9.4 Forum (`body.abb-forum`)

| Element | Line | Problem | Fix |
| --- | --- | --- | --- |
| `table.abb-two-col { 230px minmax(0,1fr) }` | [833](../abb-enhancer.user.js:833) | nav box eats 230px of 390px | `grid-template-columns: 1fr` under 720px; `.abb-side` after `.abb-main`, or turn the side nav into a horizontal scroll strip |
| `.abb-main table table td:first-child { width: 160px; white-space: nowrap }` | [864](../abb-enhancer.user.js:864) | forces horizontal page scroll on profile/PM detail grids | `width: auto; white-space: normal` under 600px, or `display: grid` label/value stacking |
| `.abb-forum-search-pop { width: 440px }` | [881](../abb-enhancer.user.js:881) | `max-width: calc(100vw - 32px)` only works once the viewport meta exists | `width: min(440px, calc(100vw - 24px))`; stack input + Go + Advanced vertically under 480px |
| `.abb-forum-tools` chip row | [870](../abb-enhancer.user.js:870) | `justify-content: flex-end` + 32px buttons wraps ragged | `justify-content: flex-start`, horizontal scroll strip with snap under 480px, 44px buttons |
| `.abb-topic-nav { white-space: nowrap; margin-left: auto }` | [724](../abb-enhancer.user.js:724) | prev/next overflow the crumb row | allow wrap and drop `margin-left: auto` under 480px |
| `.abb-topic-bar` table (Pages:) | [729](../abb-enhancer.user.js:729) | pagination cells wrap unpredictably | flex-wrap with 40px page-link targets |
| `.abb-forum-body input, textarea, select { font-size: 13px }` | [901](../abb-enhancer.user.js:901) | iOS zoom on focus | 16px under 480px |
| `.abb-forum-body input[type="submit"], button { height: 32px }` | [906](../abb-enhancer.user.js:906) | small targets site-wide in forum | 44px under 480px |
| `.abb-date .abb-multi-panel { width: 300px }` | [775](../abb-enhancer.user.js:775) | ok, but `60vh` cap plus keyboard = unusable | covered by the sheet work in §3 |
| `.abb-cat-ex` 18px exclude button | [795](../abb-enhancer.user.js:795) | 18px target, `opacity: .2` until hover — **invisible and untappable on touch** | always `opacity: 1` under `(hover: none)`; 28–32px target; keep it inside the 44px label row |
| `.abb-preset-upd / -del { width: 28px }` | [819](../abb-enhancer.user.js:819) | 28px targets | 40px under 480px |

### 9.5 Cross-cutting rules to apply once, not per-site

- Gate **every** `:hover` rule in the stylesheet behind `@media (hover: hover) and (pointer: fine)` — roughly 30 selectors currently leak sticky hover states on touch (cards [441](../abb-enhancer.user.js:441), buttons [321](../abb-enhancer.user.js:321), `.abb-cat-ex` [800](../abb-enhancer.user.js:800), `.abb-chip-check` [660](../abb-enhancer.user.js:660), forum links [718](../abb-enhancer.user.js:718)).
- One shared mobile control-size token set (`--abb-ctl-h`, `--abb-tap-min`) applied under the phone tier, instead of repeating `height: 44px` across 15 rules.
- One shared `font-size: 16px` rule for `input, select, textarea` under 480px, covering `.abb-input` [323](../abb-enhancer.user.js:323), `.abb-page-card` inputs [614](../abb-enhancer.user.js:614), forum inputs [901](../abb-enhancer.user.js:901), comment form [581](../abb-enhancer.user.js:581), date range [781](../abb-enhancer.user.js:781).
- Replace every hard-coded popover `width: Npx` with `min(Npx, calc(100vw - 24px))` and `max-height: 70dvh`.
- `#abb-grid` at [432](../abb-enhancer.user.js:432) already uses `minmax(min(100%, 500px), 1fr)` — reuse that `min()` idiom for `.abb-wallets` and `ul.columns`.

---

## 10. Sequencing across the whole pass

```mermaid
flowchart LR
    V[Step 0 viewport meta] --> T[Tier tokens and container queries]
    T --> F[Filter bar drawer]
    T --> C[Cross-cutting hover and font and tap-target rules]
    C --> B[Book page single column]
    C --> G[Forum two-col collapse and popovers]
    C --> P[Content page cards and chips]
    F --> A[Audit at 320 to 1440]
    B --> A
    G --> A
    P --> A
```

Step 0 and the tier tokens must land first: without the viewport meta nothing else is observable, and without a shared token set the later steps become 40 copy-pasted declarations.

---

## 11. Implementation steps

**Phase A — foundations (must land first)**

1. Inject/normalise the viewport meta in the `document-start` block at [`:917–923`](../abb-enhancer.user.js:917), with a `documentElement` fallback and no `maximum-scale`. Confirm on a live page that `document.querySelector('meta[name=viewport]')` exists before any breakpoint CSS is written.
2. Add a `/* ---- responsive ---- */` block at the end of the `CSS` template string (before the closing backtick at [`:915`](../abb-enhancer.user.js:915)) so responsive rules win the cascade against the base rules.
3. Define tier tokens on `#abb-root` (`--abb-ctl-h`, `--abb-tap-min`, `--abb-gutter`, `--abb-input-fs`) with desktop defaults, then override them inside the two tiers. Add `container-type: inline-size` and `container-name: abb-root` to `#abb-root`.
4. Author the tiers as `@container abb-root (max-width: 720px)` and `(max-width: 480px)`, wrapped in `@supports (container-type: inline-size)`, plus a plain `@media` fallback carrying only the critical rules (gutters, input font size, control height).

**Phase B — cross-cutting ergonomics**

5. One rule raising `input, select, textarea` to `font-size: 16px` under the phone tier, covering all five input rule groups listed in §9.5.
6. One rule set applying `min-height: var(--abb-tap-min)` to buttons, summaries, chips, download pills, nav links and checkbox label rows.
7. Wrap every `:hover` rule in `@media (hover: hover) and (pointer: fine)`; add `@media (hover: none)` overrides that force `.abb-cat-ex` to full opacity ([`:795`](../abb-enhancer.user.js:795)).
8. Add `touch-action: manipulation` to interactive controls; add `prefers-reduced-motion` and `prefers-reduced-transparency` guards.
9. Clamp every popover width with `min(Npx, calc(100vw - 24px))` and switch `60vh` caps to `70dvh`.

**Phase C — filter bar drawer**

10. In `initListMode()` markup ([`:1793`](../abb-enhancer.user.js:1793)), wrap the secondary controls in `<div class="abb-filters" id="abb-filters">`; add `<button class="abb-filters-btn" id="abb-filters-btn">Filters</button>` and a sheet shell (backdrop, panel, heading, scrollable body, sticky footer).
11. CSS: `.abb-filters { display: contents }` by default; under the phone tier it renders only inside the sheet. Neutralise popover chrome inside the sheet (`.abb-sheet .abb-multi-panel { position: static; width: auto; max-height: none; box-shadow: none; border: 0; padding: 0 }`) and hide the `⌄` chevron so each multi-select reads as an accordion section.
12. JS: open/close helpers, `Esc` + backdrop dismiss, focus trap and focus restore, `inert` on the background, and `updateFilterBadge()` reusing `hybridActive()` ([`:1869`](../abb-enhancer.user.js:1869)) plus the client-only selects.
13. Wire the footer: Clear mirrors the existing clear handlers; Apply calls the existing `refilter()` ([`:1929`](../abb-enhancer.user.js:1929)) then closes, with the live count from `visibleCount()` ([`:2431`](../abb-enhancer.user.js:2431)).
14. Sticky policy: static toolbar under the phone tier, sticky compact row under the tablet tier, `backdrop-filter` dropped on phone.

**Phase D — page-level layouts**

15. Book page: `.postContent` to one column, reduced `.post`/`.commentZone` padding, stacked `.abb-torrent` rows, `width: 100%` comment-form inputs, larger `.abb-dl` and `.postInfo a` targets.
16. Forum: `.abb-two-col` to one column with deliberate `order`, unwrapped detail-grid label cells, clamped and stacked forum-search popover, scroll-strip `.abb-forum-tools`, wrapping `.abb-topic-nav`, 44px forum buttons.
17. Content pages: reduced `.abb-page-card` padding, 44px `.abb-chip-check` and `.abb-adv-section > summary`, `minmax(min(100%, 300px), 1fr)` for `.abb-wallets`.
18. Shared chrome: reduced `#abb-root` gutters with `env(safe-area-inset-*)`, collapsed `.abb-nav` overflow, clamped `.abb-pop`/`.abb-theme-pop`, single-column `.abb-swatches`.

**Phase E — verification**

19. Audit at 320 / 375 / 430 / 768 / 1024 / 1440 across all five modes (`abb-list`, `abb-book`, `abb-content`, `abb-forum`, `abb-page`), keyboard-only flow, reduced motion, light and dark schemes, and confirm hybrid filters still persist across pages via `sessionStorage`.

---

## 12. Risks

- Adding a viewport meta changes rendering on **every** page of the site, including pages the script only colours (`body.abb-page`, [913](../abb-enhancer.user.js:913)). Untouched SMF templates that rely on the 980px virtual viewport may suddenly reflow narrow. Mitigate by auditing `initPageMode` ([2905](../abb-enhancer.user.js:2905)) output at 390px, and keep the meta injection behind a userscript menu toggle if regressions appear.
- `display: contents` on `.abb-filters` is the load-bearing trick; if it ever needs to be avoided, duplicate the container's children into the sheet instead (more JS, no CSS dependency).
- The Category panel holds 60 checkboxes; inside the sheet it must be a scrollable section, not a nested scroller competing with the sheet body — use one scroller (the sheet body) and let sections flow.
- `inert` support: fall back to `aria-hidden` + a focus guard if unavailable.
- Do not remove site stylesheets differently than today ([line 1789](../abb-enhancer.user.js:1789)) — the drawer relies on our CSS being the only source of layout.
- Collapsing `.abb-two-col` and `.postContent` to one column changes reading order; use `order` deliberately so the cover/nav does not land after a wall of text.
- `!important` is used heavily to beat SMF inline styles. New responsive rules must match or exceed that specificity, or they will lose to the existing base rules — prefer adding `!important` in the responsive block rather than restructuring the base block.
- Container queries are scoped to `#abb-root`. Confirmed this wraps every mode: `initForumMode` appends `.abb-forum-body` inside `#abb-root` ([`:2788`](../abb-enhancer.user.js:2788)), `initContentMode` appends the content card ([`:2689`](../abb-enhancer.user.js:2689)), and `initListMode` appends toolbar + grid ([`:1846`](../abb-enhancer.user.js:1846)). So `@container abb-root` is valid for forum, book and content rules too — no per-mode `@media` duplication needed.
- `body.abb-page` ([`:913`](../abb-enhancer.user.js:913)) is colour-only and has no `#abb-root`, so container queries never reach it. Its responsive behaviour comes entirely from the viewport meta; if it regresses, it needs plain `@media` rules.
