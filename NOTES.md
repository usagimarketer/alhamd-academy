# AlHamd Online Academy - Project Notes

> Naye Claude chat ya account mein sirf yeh file paste karein aur kahein:
> "Yeh mera project hai. Yahan se aage chalo." Phir jis file par kaam karna ho woh file paste karein.

Last updated: 2026-11-10

---

## 1. Project kya hai
Ek single-file website (HTML + CSS + JS, sab ek hi file mein) jo **AlHamd Online Academy** ki hai.
Is mein ek **Paper Maker** tool hai jis se MCQ aur long/short question papers print ke liye banaye jate hain.

- Hosting: **GitHub Pages** (`https://usagimarketer.github.io/alhamd-academy`). Jab bhi `main` par push hota hai, site auto update hoti hai. (Purane setup mein Netlify use hota tha; ab nahi.)
- Koi framework ya build step nahi. Bas `index.html`.

## 2. Files

| File | Kaam |
|---|---|
| `index.html` | **Live website.** GitHub Pages yehi serve karta hai. |
| `website-ARTIFACT-claude-link.html` | Claude link wali copy (Claude account se request/manzoori wala lock). |
| `website-standalone-no-lock.html` | Naya home page, bina kisi lock ke. |
| `paper-backup.json` | Paper data: 15 MCQs, logo, settings. App ke **Restore** se wapas aata hai. |
| `README.txt` | Backup ki purani ittela. |
| Fonts (`.ttf`) | Alag sambhale hue hain, repo mein nahi. |

Note: `index.html` aur `website-for-hosting-index.html` bilkul same file hain.

## 3. Website ka structure (`index.html`)
Har page ek `<section class="pg" id="p-...">` hai, `go('name')` function se badalta hai.

| Section id | Page |
|---|---|
| `p-home` | Home page (AlHamd Online Academy) |
| `p-paper` | Paper Maker (main tool) |
| `p-layout` | Layout / page settings |
| `p-gate` | Access code wali screen |
| `p-info` | Institute / info |
| `p-latex` | LaTeX compiler |
| `p-q1` | Questions editor |
| `p-prev` | Preview / print |

### Zaroori functions
- Navigation: `go`, `gateIt`
- Lock: `applyLock`, `renderGate`, `sha` (code ka SHA hash `CODE_HASH` se compare hota hai)
- Paper: `renderPaper`, `renderSecs`, `renderQ`, `addQ`, `addSec`, `printOnly`, `xpage`
- Data: `save` (localStorage key `pm2`), `norm`, `hydrate`, `loadSample`
- LaTeX: `lxCompile`, `lxSample`, `lxCopy`
- Fonts: `addFont`, `regFont`

### Bahar se kya load hota hai
- Google Fonts: Noto Nastaliq Urdu, Amiri, Noto Naskh Arabic, Carlito, Caladea, EB Garamond, Old Standard TT, Poppins
- MathJax 3.2.2 (cdnjs) math/LaTeX ke liye

## 4. Paper Maker ka data (`paper-backup.json`)
Keys: `lang, lx, secs, inst, logo, logoSize, layout, mcq, det, style, font, ufont, stu, q`

- `q` = MCQs ki list. Har item: `t` (sawal, LaTeX `$...$` chalta hai), `o` (4 options), `a` (sahi option ka index), `m` marks, `img`
- `inst` = institute name/campus/branch/address + unke font sizes
- `layout` = page size, orientation, margin, copies, border, watermark, font size, OMR, key waghera
- `secs` = long/short sections (heading, marks, attempt, items)
- `stu` = student details fields (name, roll, class, section)

## 5. Access code (lock)
- Paper Maker kholne ke liye code chahiye, baqi site sab dekh sakte hain.
- Code ka sirf **hash** `index.html` mein hai, code khud nahi.
- Browser mein unlock `localStorage` key `pm_unlock` mein yaad rehta hai.
- **Code yahan mat likhein, khaaskar agar repo public ho.**
- Yeh lock sirf client-side hai. "View Source" se kamzor ho sakta hai. Asal security nahi.
- Code kho jaye to Claude se naya code banwa kar `CODE_HASH` badal dein.

## 6. Deploy ka tareeqa
1. Change `index.html` mein karein
2. Local mein browser mein khol kar check karein
3. GitHub par commit + push
4. GitHub Pages khud deploy kar dega (repo ke Actions / Deployments tab mein status dekhein)

Repo ka suggested layout:
```
/index.html          <- live site
/NOTES.md            <- yeh file
/backup/             <- baqi backups (private repo mein behtar)
```

## 7. Ab tak ka kaam (DONE)
- [x] Home page + Paper Maker bana
- [x] MCQ, long/short sections, LaTeX support
- [x] Urdu/English fonts, logo, institute header
- [x] Access code lock
- [x] 15 MCQs ka sample data
- [x] Backup v2 (2026-11-09)
- [x] GitHub Claude se connect (2026-11-10), ab Claude seedha repo mein push kar sakta hai
- [x] Upar wali brand patti (logo + naam + "Study with USama") hata di (2026-11-10). Hero banner mein logo/naam rehta hai
- [x] Hero banner ki neeche wali line ("Study with USama • Notes, Guess Papers...") hata di (2026-11-10)
- [x] Hero banner: logo 150px (mobile 110px) aur naam 48px (mobile 34px) bara kiya (2026-11-10)
- [x] Backup v3 (2026-11-10)
- [x] Hero banner se 6 quick-link buttons hata diye; ab social buttons (WhatsApp, TikTok, Instagram, Facebook, Contact) hain, asli links ke saath (2026-11-11)
- [x] "Guess Papers" ka naam "Test Series" kiya; "Punjab Notes" ka naam "Notes"; Test Series ka icon 📝 (2026-11-11)
- [x] Notes browser: class kholne par subject cards (rang wale boxes); khali section ka message (2026-11-11)
- [x] Home par Categories sidebar (accordion): hero upar poori width, neeche sidebar + content. Smart Syllabus Exam 2027 mein 9th aur 11th ke asli Drive links (2026-11-11)
- [x] 9th Class Pairing aur 9th Text Book ke subjects: Urdu, English, Mathematics, Islamiat, Physics, Chemistry, Biology, Computer, Tarjuma-tul-Quran (baqi classes mein Science/Pak Studies pehle jaise) (2026-11-12/13)
- [x] 9th Pairing > Mathematics: pairing scheme link naye tab mein (2026-11-12)
- [x] Punjab Text Books: "Choose Your Class" glass-style cards (9-12) (2026-11-12)
- [x] Textbook detail page (Mathematics, 9th-12th): English text, metadata grid, 5-star rating, Indigo Download button, Related Textbooks, Copyright card; session 2025-27 (2026-11-12)
- [x] 9th Mathematics: asli cover (`images/9th-math-cover.jpg`), Drive download + read-online links; Views/Downloads counters (sirf usi browser mein, localStorage) (2026-11-13)
- [x] Text Books: `BOOKS` ab nested (Class -> Subject -> book); 9th-12th ke 8 subjects (Mathematics, Physics, Chemistry, Biology, English, Urdu, Islamiat, Computer) ke detail pages; related books ab usi class ke doosre subjects (2026-11-13)
- [x] 10th Text Book: Islamiat ki jagah Pakistan Studies (grid aur `BOOKS` dono mein); 9th, 11th, 12th mein Islamiat (2026-11-13)
- [x] Home cards (Text Books, Notes, Test Series, Pairing Schemes, Past Papers, Paper Maker cards) ka Glassmorphism design: blur+saturate, rim-of-light, glassy link buttons, glassy Trending pill, background orbs; light aur dark dono mode (2026-11-13)
- [x] Logo base64 se `images/logo.jpg` mein shift (index.html halki); SEO + og tags (GitHub Pages URL `https://usagimarketer.github.io/alhamd-academy`); `word-break` fix (2026-11-13)

## 8. Aage ka kaam (TODO)
- [x] (Obsolete: Netlify ab use nahi hota, site GitHub Pages par hai.)
- [ ] Paper ke short aur long questions add karna (75 marks ka poora paper)
- [ ] Notes, Text Books, Guess, Pairing, Past Papers pages mein title + link add/edit/delete ka option
- [ ] Har kitab ke PDF links (`url`/`view`) aur cover images `BOOKS` mein bharna (abhi sirf 9th Mathematics ka hai); Tarjuma-tul-Quran ke entries bhi `BOOKS` mein hain (links khali)
- [ ] Views/Downloads ki sab students ki total ginti ke liye backend/database (abhi har browser ki alag)
- [ ] Jahan ab bhi "Guess" likha ho (Netlify/purani copies) wahan bhi Test Series karna

## 9. Known masle / notes
- (yahan likhein)

## 10. Claude limit ke liye tareeqa
- Naya chat shuru karte waqt: yeh file + sirf wohi file paste karein jis mein change chahiye
- `index.html` bohat bari hai (~100 KB). Poori mat paste karein, sirf wohi function/section jo badalna hai
- Ek message mein poori request likhein
- Limit khatam hone se pehle kahein: "ab tak ka summary likho" aur sections 7-9 update kar lein
- Har bade change ke baad `index.html` ka backup le lein

- 2026-11-13: Home category cards redesigned in Neon / Gradient Glow (cyberpunk) style (dark #14141c card, blurred pink-cyan-purple glow, cyan hover on links). Replaces the earlier glassmorphism .hc2 styling. Data, text, links, icons and JS unchanged.
- 2026-11-13: GLOBAL Neon/Gradient Glow theme (CSS only, appended at end of <style>): dark :root vars, glowing body bg, glow on .card/.bt/.sm button/.sub-card/.cyc__card, glow box-shadow on .sidebar, cyan top/nav borders, gradient .btn/.bk-dl. .paper stays white/black (print safe). Dark theme is forced in all modes.
- 2026-11-13: openNotes() class subject cards now read from BOOKS["<class> Text Book"] (same subjects as Text Books); old hardcoded list kept only as fallback.
- 2026-11-13: NOTES key renamed "Maths" -> "Mathematics" (10th Class Notes) so it matches BOOKS; no duplicate card. Audited: no other key mismatches.
- 2026-11-13: GLOBAL Light Frosted Glass theme replaces the neon theme (neon CSS removed). Light vars forced in all modes, frosted .card/.hc2/.bk-box/.sidebar/.top/nav, bento .hg grid (first card spans 2x2; 1 column <=768px), glass-break click effect (CSS ::after + small click handler at end of script). .paper stays white/black. NOTE: the JS part of the request was cut off, so the click handler (sets --x/--y, toggles .is-breaking) is my own.
- 2026-11-13: Royal Sapphire colour scheme: --pr #2563eb, --accent-light #eff6ff, blue hero gradient, blue body glow, blue glass-crack SVG, light-blue icon circles (.ci), blue hover shadows. Dark-purple nav/dropdown hover now blue. .paper untouched.
- 2026-11-13: 10th Text Book > Chemistry: Drive url + view links added (cover still empty).
- 2026-11-13: 10th Chemistry cover set to ./images/10th-chemistry-cover.webp.
- 2026-11-13: Performance: glass-break effect (CSS+JS) removed; Google Fonts trimmed to Noto Nastaliq Urdu, Poppins 600/700, Inter 400-700; book cover img lazy-loaded. NOTE: Paper Maker font choices Amiri/Naskh/Calibri(Carlito)/Cambria(Caladea)/Garamond/Old Standard TT now depend on fonts installed on the device.
- 2026-11-14: Past Papers step 1: added PAST_PAPERS_DATA (sample Urdu 2026/2024, placeholder links) above BOOKS. Dashboard UI not built yet (waiting for next steps).
- 2026-11-14: Past Papers dashboard: openPastPapers()/renderPastPapersGrid() added; openNotes subject click on "<class> Past Papers" is intercepted. Years sorted newest first. Add papers in PAST_PAPERS_DATA[subject][year] = [{board,url,group}]. Data is class-independent (same for 9th/10th/11th/12th) for now.
- 2026-11-14: .year-btn pill styling (Past Papers year tabs).
- 2026-11-14: Past Papers now generated from PP_YEARS x PP_BOARDS for every class/subject (no per-paper objects). Real links go in PP_LINKS as "9th|Urdu|2026|BWP": url; missing ones show "#" placeholder card (toast "link jald add hoga"). PAST_PAPERS_DATA sample removed.
- 2026-11-14: Past Papers board card uses .board-card/.board-icon/.board-details template (e.g. Phy-9 / GI+GII-2026 / BWP). Subject abbreviations only for Physics, Chemistry, Biology, Mathematics, English; others use full name.
- 2026-11-14: Board-card CSS replaced with user version (centered cards, 160px grid). .sub-grid is now 160px/15px gap globally (also affects Notes subject grids). Added alias vars --glass-bg/--glass-border/--text-main/--text-muted.
- 2026-11-14: Mobile app-feel block (@media max-width:768px, end of CSS): fixed nav z9999, sticky scrolling top menu, 44px touch targets, 1-col home, 2-col sub-grid, scrolling year tabs, body overflow-x hidden, line-height 1.6. Paper preview on mobile now full size (zoom:1!important overrides JS auto-fit zoom) and scrolls horizontally.
- 2026-11-14: Mobile performance block (<=768px) at end of CSS: blur removed everywhere, solid white cards, compact hero (socials hidden), 2-col home grid, compact top bar, 2-col Past Papers grid. Adapted: .hero2/.sub-card keep own colours (white bg would hide white text); real class names added (.trend/.tb, .social-bar, .top.dk). .link-btn/.top-nav/.trending/.icon-box do not exist in the site (no effect); .lk keeps 44px touch size.
- 2026-11-14: Anti-zoom/overflow CSS (html/body overflow-x hidden, * max-width:100%, inputs 16px on mobile). On mobile the paper preview now reflows to screen width (no horizontal scroll) instead of full 794px; desktop paper kept at full width via .paper{max-width:none}. Search bar replacing Trending: waiting for rest of instructions.
- 2026-11-14: Trending ticker replaced by global search bar (#globalSearch + #searchResults) with autocomplete: indexes all BOOKS titles, "<class> <subject> Notes" and "Past Papers", and the Home/menu links; Enter opens first hit. JS: buildSearchIndex()/initSearch(). Ticker JS guarded (TIPS no longer shown).
- 2026-11-14: Search bar CSS replaced with user version (.search-input/.search-results/.search-item); result rows are now div.search-item.
- 2026-11-14: Search JS replaced with user version (document-level input listener; searches Book titles + 9th-12th Class Notes only, min 2 chars, no Enter/past-papers search). Previous richer version (Past Papers + per-subject Notes + menu links) is in git history (commit 30dc509).
- 2026-11-14: PAPER MAKER REMOVED completely (sections, JS, access-code gate, MathJax, bottom nav, unused CSS). File 147 KB -> ~70 KB. Top menu "Paper Maker" now has only Paid Service / Free Service (both show a "Coming soon" toast). Old full version is in git tag backup-before-paper-maker-removal (commit 71ab0a4). The access code AH-F7R9JN and paper-backup.json are no longer used.
- 2026-11-14: Paper Maker menu > Free Service now opens https://paperdesk.whisperperks.com/ in a new tab (Paid Service still "Coming soon").
- 2026-11-14: Paper Maker menu > Paid Service opens WhatsApp 923040947667 with a pre-filled message (new tab).
- 2026-11-14: Mobile (<=768px): sidebar hidden, home category cards are accordions (.link-list wrapper added in card template, .toggle-icon chevron, click handler in buildSite). Desktop unchanged. NOTE: Smart Syllabus Exam 2027 links exist only in the sidebar, so they are not reachable on mobile now.
- 2026-11-14: Accordion home cards on desktop AND mobile (compact: 15px padding, 40px icon, auto-fill 200px grid; bento span removed on desktop). Sidebar visible again on all devices (its categories were already collapsible).
- 2026-11-14: Sidebar (Categories) removed completely (HTML, JS, CSS); main content full width, cards grid auto-fill 240px. NOTE: Smart Syllabus Exam 2027 (9th/11th Drive links) existed only in the sidebar and is now gone from the site; re-add as a card/menu item if needed (links are in git history, commit 290bb0e).
- 2026-11-14: Home cards now match top menu exactly and in order: Text Books, Notes, Pairing Schemes, Test Series, Past Papers (renamed from "Past Papers (Punjab)"), Results (new, 📊 icon added to IC).
- 2026-11-14: Added PROJECT_CONTEXT.md (resume summary for new chats).
- 2026-11-14: PROJECT_CONTEXT.md updated with a quick "latest changes" section.
- 2026-11-15: Global search ab '<class> <subject> Past Papers' bhi dhoondta hai (limit 8); PAST_PAPERS_LINKS (sample 9th_Physics 2026, dummy links) add, ppUrl() pehle ise dekhta hai phir PP_LINKS.
- 2026-11-15: Home cards reorder: Smart Syllabus 2027 (highlight-card + 🔥 Important badge, 9th/11th Drive links), Pairing, Model Papers (naya, placeholder), Test Series, Text Books, Notes, Past Papers, Results.
- 2026-11-15: Bento grid hata diya: .hg ab auto-fill minmax(280px,1fr) (desktop), 1 column (mobile); sab cards same size. Smart Syllabus highlight 1px border + 1px ring (size same).
- 2026-11-15: NAV=SITE (top menu home cards jaisa order, Paper Maker menu hata); badge 'Important'->'New'; Smart Syllabus mein 10th/12th (link baqi, toast) + 🔥 New badge sab syllabus links par.
- 2026-11-15: Badge ab emoji ke baghair gradient pill '.new-badge' (NEW) — card title, syllabus links, nav dropdown.
- 2026-11-15: Paper Maker wapas main card (SITE ke aakhir mein; Paid WhatsApp + Free PaperDesk links); purana PMF const hata diya; nav mein bhi aa gaya (NAV=SITE).
- 2026-11-15: Smart Syllabus 10th ka asli Drive link add (12th abhi baqi).
- 2026-11-15: SEO: og:image + twitter:image = images/social-preview.png (1200x630 tags). NOTE: image file repo mein push hona baqi tha.
- 2026-11-15: og:image/twitter:image ab social-preview.jpg (1200x630, repo mein maujood).
- 2026-11-15: Text Books card/menu mein sirf 'Punjab Text Books' (Sindh/KPK/Federal/Balochistan/SNC hata diye).
- 2026-11-15: Home cards ab exclusive accordion (naya card kholne par purana band, ▼/▲ reset, link click card band nahi karta).
- 2026-11-15: Inner links (.lk) premium style: translucent bg, light blue border, hover gradient + slide 4px (CSS style ke aakhir mein).
- 2026-11-15: Smart Syllabus 12th ka asli Drive link add (ab 9th/10th/11th/12th sab links lage).
- 2026-11-17: 10th Class Pairing > Mathematics ka Drive link add (openNotes mein, 9th wale block ke baad).
- 2026-11-19: 10th Model Papers > Mathematics ka Drive link add (openNotes mein, Pairing wale block ke baad; NOTES object mein is naam ki entry nahi thi).
- 2026-12-15: Bugfix: PAST_PAPERS_LINKS khali (dummy 404 links hata), bk-tag click ab sirf toast (page nahi chhodta), Past Papers breadcrumb INFO('<cls> Class Past Papers').
- 2026-12-15: Latest Updates strip (UPDATES), Official Board Links card (🌐), footer disclaimer, upd-strip CSS; PROJECT_CONTEXT synced.
- 2026-11-19: Fixed PAST_PAPERS_LINKS dummy 9th_Physics 2026 links (now empty object -> '#' placeholder + toast).
- 2026-11-19: openBook() .bk-tag click now shows toast('Tag: X') instead of calling #sri.oninput (was jumping to home).
- 2026-11-19: openPastPapers() breadcrumb key fixed: INFO('<cls> Past Papers') -> INFO('<cls> Class Past Papers').
- 2026-11-19: Home 'Latest Updates' strip added (UPDATES array, 4 items: date sheet, Smart Syllabus, Model Papers, Result). Horizontal scroll on mobile.
- 2026-11-19: New home card + top-nav item 'Official Board Links' (🌐 icon): Result, Roll No Slip/Date Sheet, Model Papers & Syllabus, Rechecking, Document Verification — all open bisesargodha.edu.pk in new tab.
- 2026-11-19: Footer disclaimer added: 'Not affiliated with any board. Official BISE links open on bisesargodha.edu.pk.'
- 2026-12-15: PROJECT_CONTEXT sections 1-3 refreshed (10 cards, NAV=SITE, exclusive accordion, search, Smart Syllabus re-added).
- 2026-12-15: PERFORMANCE RULES added to PROJECT_CONTEXT section 5 (standing rules, Lighthouse mobile >= 90).
- 2026-12-15: Smart Search: SEARCH_SYN synonyms, Urdu/Arabic digit normalization, 1-char typo tolerance (lev), quick chips (focus), 'Did you mean' (lev<=2); index = SITE links + books + notes + past papers; click handling delegated (no per-item listeners). Lighthouse mobile 98.
- 2026-11-19: Smart Search upgrade: synonyms map, Urdu digit normalisation, Levenshtein-1 typo tolerance, 6 quick chips (overlay, hidden when results open), 'Did you mean' suggestion. Lighthouse mobile 98, CLS 0, TBT 0ms. Search listener extended in place (no new listener).
- 2026-11-19: Student Tools page (p-tools). Tool 1: Math Symbol Keyboard — 5 categories, tap-to-copy. Zero deps, ~2 KB. Home card 'Student Tools' 🧮.
- 2026-11-19: STUDENT TOOLS RULES added to PROJECT_CONTEXT section 5 (zero ext scripts/fonts/global listeners, own <section> per tool, scoped CSS at end, 44px targets, Lighthouse >= 90).
- 2026-11-19: Student Tools — Tool 2: Quadratic Solver (ax²+bx+c=0). Shows discriminant, nature of roots, exact + decimal roots (complex supported), vertex, axis, factorised form. Zero deps, ~2 KB. Reached from Student Tools card. Own section p-quad (#qsb).
- 2026-11-19: Student Tools — Tool 3: Scientific Calculator. Basic + scientific ops (sin/cos/tan, log, ln, √, x^y, x², π, e, (), %, ±), DEG/RAD toggle, safe evaluation (own tokenizer + recursive-descent parser; no eval/new Function at all). Zero deps, ~6 KB. Own section p-calc (#clb). Reached from Student Tools card.
- 2026-12-17: Student Tools — Tool 4: GPA / Percentage Calculator. Class/group select + subject rows (name, obtained, total, add/remove). Per-subject percentage/grade/GPA, overall percentage + grade + GPA (Punjab board scale). Zero deps, ~5 KB. Own section p-gpa (#gpb).
- 2026-12-17: Student Tools — Tool 5: Formula Cheat Sheet. 7 categories, 35 formulas (exact user list), live search across all categories, tap-to-copy. Zero deps, ~4.5 KB. Own section p-formula (#fcb).
- 2026-12-17: Student Tools — Tool 6: Unit Converter (Length, Weight, Temperature, Area, Speed, Time). Live convert, swap, copy; 6 sig. digits. Zero deps, ~4 KB. Own section p-unit (#ucb).
- 2026-12-17: Student Tools — Tool 7: Random Test Generator. Class/subject/count select, shuffled MCQs (MCQ_BANK: 10 SAMPLE placeholder MCQs for 9th Mathematics only), Show Answers + score, last 5 scores in localStorage (tg_hist_<cls>_<sub>). Zero deps, ~5.3 KB. Own section p-test (#tgb).
- 2026-12-19: Deleted Syllabus (Mark on Book) structure: DELETED data (10th|Physics ch 10-21, titles/urls empty), openDeleted(), button on 10th Physics book page only, section p-deleted (#dlb). No card/search yet. ~2.5 KB.
- 2026-12-19: Home card 'Deleted Syllabus' (after Smart Syllabus, link -> openDeleted('10th','Physics'), small 'Updated' note .upd-note). Book-page button kept. Cards now 12.
- 2026-12-19: DELETED['10th|Physics'] chapter titles 10-21 filled (urls still empty).
- 2026-12-19: Sticky WhatsApp button (#waSticky, all pages, bottom-right) + Lead magnet card (.lm-card, below hero, FREE PDF 9th Math Pairing Scheme 2027 -> WhatsApp). ~3 KB.
- Online Tuition page (p-tuition) + registration form -> WhatsApp pre-filled; first SITE card; no backend. (+4.3 KB, LH 98)
- Removed FREE PDF lead-magnet card (.lm-* CSS); tuition WhatsApp link got own .tu-wa style; #waSticky kept.
- 2026-12-21: TASK 21 Board Updates page (p-updates, openBoardUpdates, BOARD_UPDATES replaces UPDATES; home strip + search read it; SITE card after Smart Syllabus). +6.9 KB, LH mobile 98.
- 2026-12-21: TASK 22 Important Announcements popup (ANNOUNCEMENTS array, annOpen modal, red banner on Board Updates page only; manual arrows/dots, Esc/overlay close, no autoplay). +5.3 KB (128.6 KB total), LH mobile 98.
- 2026-12-21: TASK 22b Mock Date Sheet links added (Drive url + official PDF) to ANNOUNCEMENTS and first BOARD_UPDATES row; 'Official PDF' link in modal and row.
- 2026-12-21: TASK 18b-3 Deleted Syllabus 10th Physics Chapter 10 Drive link added (ch 11-21 still empty).
- 2026-12-21: TASK 18b-4 Deleted Syllabus 10th Physics Chapter 11 Drive link added.
- 2026-12-21: TASK 18b-5 Deleted Syllabus 10th Physics Chapter 12 Drive link added.
- 2026-12-21: TASK 18b-6 Deleted Syllabus 10th Physics Chapter 13 Drive link added.
- 2026-12-23: TASK 18b-7 Deleted Syllabus 10th Physics Chapters 14-21 Drive links added (all 10-21 now filled).
- 2026-12-23: TASK 18f 10th Mathematics Deleted Syllabus (12 Units + Drive links), openDeleted Unit/Chapter wording, book-page button, search parity.
- 2026-12-23: Home 'Deleted Syllabus' card got 'Mathematics 10th — Mark on Book' button.
- 2026-12-23: TASK 23 cursor/touch-following dot pattern (#cursorPattern, rAF lerp .12, reduced-motion off, no blur). +2.7 KB, LH mobile 97.
- 2026-12-23: TASK 23b cursor pattern darker (2 dot layers rgba(30,64,175,.48/.28), mobile opacity .85).
- 2026-12-23: TASK 24 Navy+Gold theme, new logo images/logo.webp (BRAND), hero tagline 'Learn • Prepare • Excel', hero auto-adjusts mobile. +1.9 KB (138.1 KB), LH mobile 97.
- 2026-12-23: TASK 24b hero tagline now Urdu quote (rtl, Nastaliq font stack: Jameel Kasheeda -> Noto Nastaliq Urdu fallback); no new font loaded.
- 2026-12-23: TASK 25 pencil cursor follower (#pencilFollower, desktop fine-pointer only; off on touch/reduced-motion). #cursorPattern now also off on coarse pointers (display:none + JS skip).
- 2026-12-23: TASK 26 cursor pattern changed from dots to math symbols (inline SVG data URI, CSS only, no extra request).
- 2026-12-23: TASK 27 bigger/spaced math symbols, pattern + pencil now visible on mobile, ONE shared rAF loop (continuous drift), translucent no-blur cards on mobile. LH mobile 97.
- 2026-12-23: TASK 24c Urdu hero tagline centred + larger (26-36px) on desktop >=769px; mobile unchanged.
- 2026-12-24: TASK 28 book + graduation cap added to cursor pattern SVG tile (260px; mobile 220px). CSS only; SVG paths self-closed to keep the data URI valid.
- 2026-12-24: TASK 29 icon constellation canvas (#constellationCanvas, sprites ∑π√∞θΔx²≠ + book + cap, own rAF, 36 nodes desktop/18 mobile@30fps, pauses when hidden) replaces #cursorPattern (hidden). +4.4 KB (149.4 KB), LH mobile 97.
- 2026-12-24: TASK 18e-3 replaced all 12 Drive links in DELETED['10th|Mathematics'].
- 2026-12-24: TASK 18e-4 10th Mathematics Deleted Syllabus: added Answers + Glossary rows after Unit 12 (A/G badges, subtitle '12 Units + 2'); search shows them by title.
- 2026-12-24 TASK 30: constellation canvas upgraded — 11 colorful educational vector icon sprites + 5 math symbols (offscreen 40x40), 52/26 nodes, darker navy/gold lines, opacity .95/.85, batched Path2D, single rAF.
- 2026-12-24 TASK 31: constellation — 6 icons (removed videoBook/atomBook/classroom/school/calcRuler) + 6 math symbols, 36/18 nodes, link dist 115/95, same-icon pairs not linked, pulsing line alpha + sparkle segments on close links (max 20), gold pointer lines.
- 2026-12-24 TASK 32: pencil cursor follower removed completely (HTML, .pf CSS, pencil JS); #cursorPattern loop + constellation untouched.
- 2026-12-25 TASK 33: Student Portal (STUDENTS data, ?student=Name auto-login, floating #stuFab, homework PDF + WhatsApp CTA).
- 2026-12-25 TASK 33b: Subhan Homework 1 PDF link added.
- 2026-12-25 TASK 33c: Subhan Homework 1 PDF link replaced.
- 2026-12-25 TASK 34: Class 8 Notes (Mathematics, Domain>Sub-Domain>Exercise c8 cards, SITE Notes link, search).
- 2026-12-26 TASK 35: Class 8 Exercise now has Handwritten + New PDF rows (H/N badge, gold/navy pill, own Download button).
- 2026-12-26 TASK 35b: 'Factorisation' -> 'Factorization'; Class 8 exercise = ONE row with two buttons (✍️ Handwritten / ✨ New).
- 2026-12-26 TASK 31bc: constellation sprites — removed bulbBook, colorBulb, paperPlane; added ∫, d/dx, f(x), α, β, γ (pool = 3 icons + 12 math).
- 2026-12-26 TASK 36: Exercise 2.16 Drive links (Handwritten + New) open in in-site embedded viewer (.c8-view, iframe /preview, .pdfblk toolbar cover, Close PDF, context menu blocked); no new tab.
- 2026-12-26 TASK 37: Exercise 2.16 embedded iframe viewer removed; per type (Handwritten/New) 👁 View (Drive /preview, new tab) + ⬇ Download (uc?export=download) icon buttons.
- 2026-12-26 TASK 38-1: Class 8 Notes hub — stats line (countC8) + SNC 2025–26 / Updated pills + live filter input on Domain/Sub-Domain/Exercise lists.
- 2026-12-26 TASK 38-2: Exercise 2.16 = one card with Handwritten|New segmented toggle, 👁/⬇ icon buttons and per-file view/download counters (localStorage c8_<id>_v/_d).
- 2026-12-26 TASK 38-3: Class 8 Notes bottom nav (.c8-nav) — Previous/Next among siblings, Share on WhatsApp, Back to Notes (Mathematics and deeper levels).
- 2026-12-26 TASK 38-4: Class 8 Notes in global search (sIndex builds subject/domain/sub-domain/exercise/Handwritten+New entries from NOTES; same listener, cap 8).
- 2026-12-26 TASK 38-2b: Exercise 2.16 toggle+icons replaced by two premium buttons (✨ New, ✍️ Handwritten) opening Drive /view in new tab; open counters c8_<id>_o; old .c8-toggle/.c8-icon-btn CSS removed.
- 2026-12-26 TASK 39: all 'Wapas' back buttons (11 + p-info) now premium '← Back' / '← Back to Home' with shared .back-btn class; ids/handlers unchanged.
- 2026-12-26 TASK 40: Class 8 Sub-Domain (iii) Linear Equations and Inequalities + Exercise 2.17 (New + Handwritten) added to NOTES data; rendering and search are generic, hub stats now 1 Domain · 2 Sub-Domain · 2 Exercise.
- 2026-12-26 TASK 41: 6 micro-animations (magnetic buttons desktop, squash :active, tab pill glide for year/board tabs, search focus/results expand, origin-aware nav dropdown, heart pop on favorite); CSS at end of <style>, JS IIFE at end of <script>, reduced-motion respected.
- 2026-12-26 TASK 41 (revised spec): magnetic class on whatsapp/#stuFab/#annOpen, squash incl .lk/.back-btn, ddPop origin left/right, CSS-only search/heart anims, reduced-motion + scroll-behavior; heart JS removed.
- 2026-12-26 TASK 42: #stuFab redesigned as 66/62px circular Navy+Gold button with 🎓 icon + side tag (updateStuFab now sets #stuFabTag, not textContent), stacked above #waSticky with no overlap; pulse ring, reduced-motion safe.
- 2026-12-26 TASK 43: Subhan homework: Exercise 2.17 — Linear Equations and Inequalities (New) added at top (2026-12-26, PDF link); Homework 1 unchanged.
- 2026-12-27 TASK 44: Winter theme: constellation canvas + #cursorPattern removed (HTML/CSS/JS), #winterCanvas snow+fog added (single rAF, DPR cap, pauses when hidden, reduced-motion off), 10-shade winter palette applied.
- 2026-12-27 TASK 45: Winter Night theme (7-colour palette override at end of <style> + readability fixes for headings/breadcrumbs/past-paper cards); #winterCanvas now snow 68/32 + icy bokeh 12/8 + 2 fog bands; replaces the day palette from TASK 44; constellation/cursor icons stay removed.
- 2026-12-27 TASK 46: #winterCanvas upgraded to cinematic layered snow (3 depth layers, pre-rendered dot/crystal sprites, wind+gusts, bokeh+fog bands), z-index 2 above content; fixed .top losing sticky (removed it from 'main,.top' rule).
- 2026-12-27 TASK 46b: winter snow: larger flakes/crystals (near crystals 9–15px, mobile 7–12px), slower fall (mobile ×0.8), slower rotation, gentler wind; more crystals (mid 20%, near 35%).
- 2026-12-27 TASK 47: home cards hanging-tag 3D style + gentle sway; auto exclusive accordion cycle every 3.6s (only on home, top of page, tab visible); pauses 12s on click/scroll; setEx() helper shared with click toggle.
- 2026-12-27 TASK 48: TASK 47 hanging-tag/sway removed; 3D cubic .hc2 cards + flipReveal on link-list + cardTilt (flipNow) on auto-cycle; 3D press style for .lk/.bk-tag/.bk-act/.year-btn/.bu-tab/.stu-dl (.c8-btn only transform, keeps its gold premium look).
- 2026-12-27 TASK 49: Prism 3D home cards (.prism-sheen, --accent/--glow vars, desktop mouse tilt via one delegated listener on #site), prism press tabs, mobile 2-col compact tiles (expanded card spans full row); .c8-btn keeps its gold premium look.
- 2026-12-27 TASK 50: LIGHT winter theme (dark text), hexagonal boxes (.hc2/.sub-card/.board-card/opened .lk via clip-path + layered border), mobile 3-per-row; winter canvas sprites recoloured icy blue (#81CEDC/#357FA7) for light bg.
- 2026-12-27 TASK 50b: hexagonal shapes reverted (no clip-path/--hex left); rounded light prism cards + rounded inner tabs; light theme, icy snow and mobile 3-per-row kept.
- 2026-12-27 TASK 51: Real winter look: white snow sprites (alpha far .35-.55, mid/near .65-.95), icy sky background, blue-gradient cards with colorful icons, light frosted sub-tabs, mobile 3-per-row kept.
- 2026-12-27 TASK 52: Online Tuition page fully English (labels, steps, placeholders, toast, WhatsApp prefill); form logic and numbers unchanged.
- 2026-12-27 TASK 53: 10th Notes Mathematics: Unit 06: Vectors in Plane → Exercise 6.1 (New/Handwritten placeholders); openNotes renders any exercise object with New/Handwritten as c8-card with premium buttons (empty link → 'Link jald add hoga'); 10th units/exercises added to search index (cap 8).
- 2026-12-27 TASK 53b: Exercise 6.1 (10th Math, Unit 06) New and Handwritten Drive links added.
- 2026-12-27 TASK 54: 9th–12th Class Notes unit list (class → subject) now .unit-btn cards (number badge, name without 'Unit NN:', chevron); other .lk and 8th c8 cards unchanged.
- 2026-12-27 TASK 54b: unit cards show 'UNIT' under the badge number and full label 'Unit N — name'.
- 2026-12-27 TASK 55: NEW badge on every 10th Class Notes link (home accordion, nav dropdown, class/subject page heading, global search result); existing .new-badge style reused.
- 2026-12-27 TASK 55b: NEW badge on the home 'Notes' card title (mobile badge size tuned for 3-per-row tiles).
- 2026-12-27 TASK 56: top loading bar (#topLoader): runs on page load and short pulse on nav/lk/unit-btn/c8-card/sub-card/board-card clicks (300ms debounce); no intervals.
- 2026-12-31 TASK 60: admission.html created (10th admissions, packages, validated form, WhatsApp auto-open + Copy/JSON, localStorage 'alhamd_admissions', admin view + CSV); Home hero gold CTA + 'Admissions Open' prepended to SITE.
- 2026-12-31 TASK 60b: Class 8 Math Sub-Domain (iii): Exercise 2.18 added (New Drive link; Handwritten empty placeholder). Hub stats now 1 Domain · 2 Sub-Domain · 3 Exercise.
2026-12-31 TASK 61 Wording '10th Class Admissions Open' -> '10 Class Test Series' (admission.html title/meta/H1/WhatsApp line, home CTA, SITE card). Text only.
- 2027-01-01: NEW YEAR 2027 THEME - winter snow canvas + JS removed; new CSS-only theme block at end of <style> (midnight navy + gold, white cards, 2027 hero badge). Data/markup unchanged. Tested 1200px + 390px: no JS errors, no horizontal overflow, no backdrop-filter on mobile.
- 2027-01-01: TASK 62 - Class 8 Math Sub-Domain (ii): Exercise 2.14 added (Handwritten + New Drive links). NEW badge added to 8th Class Notes tab (top menu, Notes card, 8th page heading, search). Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: TASK 63 - "Official Board Links" tab/card removed permanently from SITE (tab, home card, dropdown, search index all gone). PROJECT_CONTEXT synced. Tested 1200px + 390px: 14 tabs, no JS errors, no horizontal overflow.
- 2027-01-01: Footer sentence "Official BISE links open on bisesargodha.edu.pk." removed (Official Board Links tab is gone). Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Footer affiliation line replaced with "Aapki kamyabi, hamara mission" (board disclaimer remains on Board Updates page). Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Footer name changed to "Muhammad Usama Hanif (BS Mathematics + MS Mathematics)". Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Name changed everywhere on index.html: "Sir USama" -> "Muhammad Usama Hanif" (BS Mathematics + MS Mathematics on tuition page). Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Results home card + top menu entry removed completely (SITE entry deleted; search index follows SITE). Board Updates Result filter untouched. Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Board Updates card removed completely (home card, top menu, search hook). Board Updates page code/data left in place but unreachable. Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Model Papers home card + top menu entry + search chip removed. Underlying data/pages left in code (no visible entry). Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Leftover Model Papers code removed (10th Model Papers Mathematics redirect). Only remaining mention: a Board Updates record line (kept, it is data not the card). Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Final Model Papers leftovers removed: search synonym "model paper" and Board Updates record "BISE Sargodha Model Papers & Syllabus". Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: Home card accordion turned OFF: auto-rotation (setInterval) and click toggle removed; all link lists always visible; toggle arrow hidden. Mobile shows cards in a single column. Tested 1200px + 390px: no JS errors, no horizontal overflow, 37/37 links visible, no class changes over time.
- 2027-01-01: 3D glossy look added (CSS only): extruded gold shadows on cards, top gloss highlight, pill-style link buttons, lighter depth on mobile. No blur or new images on mobile. Tested 1200px + 390px: no JS errors, no horizontal overflow, 37/37 links visible.
- 2027-01-01: Student Portal FAB pulse animation stopped (infinite -> none). Project rule: no infinite CSS animations. Tested 1200px + 390px: 0 infinite animations, no JS errors, no horizontal overflow.
- 2027-01-01: Docs fixed: NOTES.md hosting now GitHub Pages (was wrongly Netlify); stale Netlify checklist item marked obsolete. No site code changed.
- 2027-01-01: Dead function c8meta removed (no callers). .sidebar-wrap kept (used in markup, spacing). Tested 1200px + 390px: no JS errors, 8th Class notes page renders, no horizontal overflow.
- 2027-01-01: 10th Class Mathematics notes: SNC replaced by PECTAA on exercise cards; header pills PECTAA + New Syllabus 2026-27 added (8th class unchanged). Tested 1200px + 390px: no JS errors, no horizontal overflow.
- 2027-01-01: 10th Math Unit 02: Exercise 2.6 added (New Drive link). Tested 1200px + 390px: no JS errors, no horizontal overflow, 2.1 and 2.6 both show.
- 2027-01-02: v2 redesign PHASE 1 (Home only, plain CSS, scoped to body.home-v2): green+gold palette, serif headings (Crimson Pro), white cards, pill links. Other pages unchanged. Added Crimson Pro + Lato fonts (display=swap). Tested 1280px + 390px: no JS errors, 37/37 links visible, no horizontal overflow.
- 2027-01-02: v2 PHASE 2: base green palette on all pages (body.v2) + Notes/Books pages restyled (green top bar, serif headings, cards, pills). Tested 1280px + 390px: no JS errors, no horizontal overflow.
- 2027-01-02: v2 PHASE 3: Tuition, all Student Tools, Punjab Text Books class/detail pages and standalone Admission restyled with scoped green/gold CSS + mobile polish. Data, text, links and JS unchanged. Playwright 1200px + 390px: 74 checks passed, no JS errors or horizontal overflow, 37/37 home links visible, mobile backdrop-filter 0. Lighthouse mobile remains below 90 (71 uncompressed / 80 gzip; baseline 73 uncompressed) because of the existing render-blocking Google Fonts setup; existing font links and logic were not changed.
Phase 3 (v2): Tuition + Tools (symbols/quad/calc/gpa/formula/unit/test-gen) + Books detail + legacy-var remap to green/gold on all pages; admission.html rebranded to deep green with Crimson Pro/Lato; home pixel-unchanged (verified OLD vs NEW computed styles); Playwright PASS 1280px+390px (0 JS errors, no overflow, 37/37 home links).
- 2027-01-02: v2 PHASE 4: desktop (>=1024px) left sidebar navigation with logo brand; dropdowns open to the right of sidebar; main content shifted. Mobile unchanged (top bar). Tested 1280px + 390px: no JS errors, no horizontal overflow, 37/37 links visible, dropdown positioned correctly.
- 2027-01-02: v2 PHASE 4b: lead educator card added to desktop sidebar (name, BS+MS Mathematics, existing WhatsApp link). Mobile unchanged. Tested 1280px + 390px: no JS errors, no horizontal overflow, 37/37 links visible.
- 2027-01-02: admission page: form inputs, selects and read-only package field changed from navy to green (class-scoped body.adm-green, CSS only). Tested 1280px + 390px: no JS errors, no horizontal overflow.
- 2027-01-02: admission page: subject chips changed from navy to green (selected chip highlighted), class-scoped body.adm-green .subs .chk, CSS only. Tested 1280px + 390px: no JS errors, no horizontal overflow.
- 2027-01-02: 10th Math Unit 02: Exercise 2.4 added (New Drive link, returned HTTP 200). Order: 2.1, 2.4, 2.6. Tested 1280px + 390px: no JS errors, no horizontal overflow, all three exercises listed.
- 2027-01-02: admission page: "Take a Test" section removed (HTML + its JS: startTest handler, syncTest). Admin saved-entries box kept. Tested 1280px + 390px: no JS errors from page code, no horizontal overflow.
