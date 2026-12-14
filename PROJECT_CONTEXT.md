# PROJECT_CONTEXT.md — AlHamd Online Academy (resume file)

Owner: Sir USama (MS Mathematics, Punjab). Languages: Roman Urdu + English.
Repo: `usagimarketer/alhamd-academy` (branch `main`) · Live: https://usagimarketer.github.io/alhamd-academy
Last updated: 2026-11-19 · Also see `NOTES.md` (running change log + TODO).

## 0. Latest changes (quick list, newest state)
- UI/UX: mobile speed optimised (no blur, solid white cards on mobile); home cards are collapsible accordions on all devices; Sidebar CSS/wrapper still present but dead (not rendered). Home = hero + Latest Updates strip + search bar + 10 accordion cards + footer.
- Home cards (SITE = NAV order): Smart Syllabus 2027, Pairing Schemes, Model Papers, Test Series, Text Books, Notes, Past Papers, Results, Paper Maker, Official Board Links.
- Features: global Search bar on Home (searches Books + Notes + Past Papers); Paper Maker menu = Paid (WhatsApp) + Free (PaperDesk); Latest Updates strip (UPDATES array, top of home); Official Board Links card (BISE Sargodha links in new tab); footer disclaimer.
- Search upgraded to Smart Search: synonyms (book/kitab, paper/pastpaper, syllabus, notes, pairing, result, test), Urdu digits ۹-۱۲ → 9-12, 1-char typo tolerance, quick chips under search bar (overlay), Did-you-mean suggestion.
- Real links present: 9th Math + 10th Chemistry books, Smart Syllabus 9th-12th, 9th/10th Math Pairing, 10th Math Model Papers, BISE Sargodha official links.
- Pending: remaining ~31 book Drive url/view + covers; real PP_LINKS past-paper links (all '#'); add/edit/delete UI for Notes/Pairing/Test Series/Past Papers; global view/download counters (needs backend).

## 1. Project overview
- Single-file static site: **`index.html`** (plain HTML + CSS + JS, no frameworks), plus `images/` (`logo.jpg`, `9th-math-cover.jpg`, `10th-chemistry-cover.webp`), `NOTES.md`, `README.md`.
- Pages are `<section class="pg" id="p-...">`: `p-home`, `p-info`, `p-notes` (all Notes / Past Papers / Text Book pages render into `#nb`). `go(t)` switches pages.
- Design: **Light Frosted Glass** theme with **Royal Sapphire** accent (`--pr:#2563eb`, `--accent-light:#eff6ff`), blue hero gradient, soft blue background glow, glass cards. Light theme is forced in every mode. Home cards are compact **accordion tiles** in an auto-fill grid (the old Bento 2x2 span was removed on desktop; on mobile the first card spans 2 columns).
- Home = hero (logo, title, social buttons) → Latest Updates strip → search bar → 10 accordion category cards → footer (with disclaimer). The Sidebar/Categories list was REMOVED (see below).

## 2. Completed features (current state)
- **Responsive layout**: desktop + mobile (`@media (max-width:768px)` blocks at the end of the CSS): sticky scrolling top menu, bottom nav removed, 44px touch targets, home card grid is uniform (`repeat(auto-fill,minmax(280px,1fr))` desktop, 1 column mobile), compact hero (social buttons hidden on mobile), `html/body` overflow-x hidden, inputs 16px (iOS no-zoom).
- **Top menu (`NAV = SITE`)**: same 10 items and order as the home cards. The old `PMF` dropdown is gone; Paper Maker is now a normal card: **Paid Service (WhatsApp)** → `https://wa.me/923040947667?text=...` (new tab); **Free Service (PaperDesk)** → `https://paperdesk.whisperperks.com/` (new tab).
- **Home cards (`SITE`)**: Smart Syllabus 2027 (red highlight border + gradient `NEW` pill; 9th/10th/11th/12th Drive links), Pairing Schemes, Model Papers, Test Series, Text Books (Punjab Text Books only), Notes, Past Papers, Results, Paper Maker, Official Board Links (BISE Sargodha). Each is an **exclusive accordion** (`.hc2` + `.lk` links + `.toggle-icon`, `.expanded` class, click handler in `buildSite()`; opening one closes the others; link clicks do not close the card). Icons come from the small `IC` object via `circ()` (keys: 📚 🎓 📝 📋 📑 📊 🌐 — a new card needs a new key here). Hard-coded links live in `openNotes` (9th/10th Math Pairing, 10th Math Model Papers). Latest Updates strip comes from the `UPDATES` array.
- **Search bar** (`#globalSearch`, `#searchResults`): the user's own document-level `input` listener (extended in place, results clicks via the existing document click listener). It searches Books + Notes + Past Papers (+ home card links) with synonyms + Urdu digits + 1-char typo tolerance, min 2 characters, up to 8 hits, plus 6 quick chips + Did-you-mean. (NO Enter-key support; an earlier richer version exists in git commit `30dc509` if ever wanted.)
- **Past Papers** (`openPastPapers`, `renderPastPapersGrid`): clicking a subject inside "<class> Past Papers" is intercepted in `openNotes` and shows year tabs + a grid of boards, generated from `PP_YEARS = ['2026','2024','2023','2022','2021','2019','2018']` and `PP_BOARDS = ['BWP','LHR','SGD','GUJ','RWP','MTN','SWL','FBD','DGK']` for every class/subject (no per-paper objects). Real links go in **`PP_LINKS`** with key `'Class|Subject|Year|Board'` (e.g. `'9th|Urdu|2026|BWP'`); missing links show a dimmed card + toast "link jald add kiya jayega".
- **Text Books** (`openTextBooks` → class chooser → subject grid → `openBook(b)` detail page): cover, metadata, Read Online / Download PDF (Drive), related books, view/download counters in localStorage (per browser only). Data: **`BOOKS`** nested `BOOKS['<9th|10th|11th|12th> Text Book'][Subject] = {cls,title,cover,url,view,size,author,views,downloads,updated,year,session,rating,overview}`. Session is 2025-27. 10th has *Pakistan Studies* instead of Islamiat.
- **Notes browser** (`openNotes(p)`; data in **`NOTES`**): class → subject cards (rendered from `BOOKS['<class> Text Book']` subject keys, so they always match Text Books) → unit → exercise → question → Drive PDF preview. `NOTES['10th Class Notes']` has real data under key `'Mathematics'`. `INFO(name)()` opens any "<class> <kind>" page (Notes, Pairing, Test Series, Past Papers, Result).
- Other: hero social links (WhatsApp 923040947667, TikTok alhamd_online_academy, Instagram sirusamahanif, Facebook muhammadusamahanif1819, email alhamdonlineacademy30@gmail.com), SEO/og meta tags, lazy-loaded book covers, Google Fonts trimmed to Noto Nastaliq Urdu + Poppins + Inter.

## 3. Removed on purpose (do NOT bring back unless asked)
- **Paper Maker app is DELETED, not hidden** (all its sections, JS, access-code gate, MathJax, bottom nav, CSS; the file went from 147 KB to ~70 KB). Full old version: git commit `71ab0a4` (`git checkout 71ab0a4 -- index.html`). The old access code `AH-F7R9JN` and `paper-backup.json` are obsolete.
- **Sidebar / Categories list removed** (no `.sidebar`, `.cat-btn`, `.cat-sub`, `catData` any more).
- Neon/cyberpunk theme, glass-break click effect, Trending ticker (replaced by search), the old sidebar Smart Syllabus bar (now a proper home card).
- Smart Syllabus 2027 (9th–12th) was re-added as the first home card, so the old sidebar-only links are no longer missing.

## 4. Pending tasks / what's next
1. Remaining ~31 Text Books: real Google Drive links (`url` + `view`) in `BOOKS` + cover images in `images/` (`cover:'./images/<name>.webp'`).
2. Real Past Paper links in `PP_LINKS` (all `#` now; `PAST_PAPERS_LINKS` is an empty object and takes priority when filled).
3. Add/edit/delete UI for Notes, Pairing, Test Series and Past Papers links.
4. Optional: global view/download counters (needs a backend).

## 5. CRITICAL RULES (always follow)
- **STUDENT TOOLS RULES (every new tool):** zero external scripts, zero new fonts, zero new global listeners (use one element-level handler on the tool's own container). Each tool = its own `<section class="pg" id="p-...">`, CSS scoped by class and added at the END of `<style>`. 44px min touch target. Mobile: no blur. Lighthouse mobile >= 90 after every commit. Do NOT touch the `globalSearch` listener, mobile `@media` blocks, or the Google Fonts link. (Tool 1 = Math Symbol Keyboard, `openTools('symbols')`, renders into `#tb` inside `p-tools`.)
- **PERFORMANCE RULES (no exceptions):** no new CDN scripts/fonts/libraries (only existing Google Fonts: Noto Nastaliq Urdu, Poppins, Inter). No `backdrop-filter` outside the existing desktop-only blocks; mobile (<=768px) stays solid white, blur none. No infinite CSS animations, no JS `setInterval`/`setTimeout` polling. New images: `loading="lazy" decoding="async"`, WebP, <100 KB, width/height set. New list/grid <= 20 items at once (or lazy-render on click). Event delegation (one parent listener), never listeners inside loops. Do NOT touch: `globalSearch` listener, mobile `@media` blocks, Google Fonts link, existing lazy-loading. After every change test mobile 390px + Lighthouse mobile Performance >= 90 (revert + report if lower). New CSS goes at the END of `<style>`, class-scoped; never rewrite existing rules.
- Replies short; show only changed lines. **Never send zip files or whole HTML files.**
- Workflow every time: `git pull origin main` first → patch with exact string replacement → JS syntax check → Playwright test (desktop 1200px + mobile 390px, no JS errors, no horizontal overflow) → append a line to `NOTES.md` → commit with trailers `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` and `Claude-Session: ...` → `git push origin HEAD` automatically → sync the Project doc (`project_write path=index.html`).
- **Do not use heavy `backdrop-filter` on mobile** (it causes lag): mobile blocks use `backdrop-filter:none` and solid `#ffffff` cards. Keep the hero and the coloured `.sub-card` tiles on their own colours (a white background would hide their white text).
- **Do not modify the Search logic** (the user's own `globalSearch` listener) unless explicitly asked.
- If a Paper Maker/print layout is ever rebuilt: `.paper` must stay white background + black text for printing (the old `.paper` CSS no longer exists in the file). LaTeX papers: A4, 0.8 cm margins, 12 pt, `\dfrac` never `\frac`.
- The user's handwritten notes/formulas must be used exactly as written. Do not invent data (leave blank / placeholder). If a pasted prompt has unfilled placeholders, ask once.
- Data on the live site (counters, saved items) is per-browser (localStorage) only.
- Pasted code from the user may be cut off or use class names that do not exist (e.g. `.link-btn`, `.top-nav`); check the real names in `index.html` first and tell the user what was adapted.
