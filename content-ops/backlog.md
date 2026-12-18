# Content backlog

Topic queue for the blog. Every row was checked against `keyword-map.csv` on
2026-07-19; rows marked **owned** must be refreshed at their existing URL, never
written as a new post. CTA targets are real pages on this site — nothing else.

Mode B (mining) appends new candidates here; writing a post moves its row to
`keyword-map.csv` with `type=blog, status=live`.

## Queued

| # | Question (paraphrased, from community threads) | Primary keyword | Category | Tool CTA | Notes |
|---|---|---|---|---|---|
| 10 | Getting an EPUB accepted by OverDrive/Libby | publish epub to libraries | How-to | /epub-validator | Store-specific rules on top of the spec. GATE (recorded 2026-08-05): platform claims need fetch-verified primary sources; the sandboxed publisher run's network policy denies external fetches — write in a session with web access |
| — | ~~Typo found in an already-published ebook — fix and re-upload workflow~~ | fix typo in published ebook | How-to | /epub-metadata-editor | SHIPPED 2026-08-13 → /blog/fix-typo-in-published-ebook (Mode B fallback: no web access this run, so per the skill the top un-gated Queued row was taken — rows 10/19 egress-gated, Aug rows 15/17/18 still reader-gated, /epub-reader engine still absent from registry.js as of this run. NOTE for engineering, found while producing artifacts: editMetadata's zipOut re-deflates the mimetype entry — output opens fine but loses the stored-at-byte-38 layout; per-file STORE override would fix it.) |
| — | ~~Fixed-layout EPUB keeps failing in Kindle Previewer~~ | fixed layout epub problems | Formats explained | — (informational) | SHIPPED 2026-08-14 → /blog/fixed-layout-epub-problems (Mode B fallback: no web access this run — egress proxy 403 on all fetches — so per the skill the top un-gated Queued row was taken; row 10/19 egress-gated, Aug rows 15/17/18 still reader-gated: /epub-reader has no engine in registry.js as of this run. Written as the three-clause mechanism post; Kindle Previewer claims omitted — untestable headless, post says so. Tools row 13 mentioned as "no fixed-layout tooling" — post honestly shows epub-to-pdf flattening the demo instead) |
| — | ~~How do I edit an EPUB (metadata / cover / styling / text)~~ | how to edit an epub file | How-to | /epub-metadata-editor | SHIPPED 2026-08-17 → /blog/edit-an-epub (Mode B: no web access this run — proxy 403 on all fetches — and all assigned Aug rows shipped or gated: 15/17/18/20 reader-gated, /epub-reader engine still absent from registry.js this run; 10/19 egress-gated; mined the job:edit cluster instead, ~700/mo informational family at kd 3–10, no owner in keyword-map. Live metadata-editor run on specimen.epub this session: author Unknown→fixed, only content.opf changed in the archive, output validated — two screenshots. Backups from the same pass: "how to use epub files" ~220/mo (overlap-check vs what-is-an-epub-file first); job:merge informational tail ~280/mo (transactional owned by /merge-epub — likely enrichment, not a new URL)) |
| — | ~~Is an EPUB file safe to open — can it carry a virus or track me?~~ | is epub safe | Formats explained | /epub-validator | SHIPPED 2026-08-19 → /blog/is-epub-safe (Mode B: no web access this run — proxy 403 on all fetches — and every assigned Aug row shipped or gated: 15/17/18/20 reader-gated (/epub-reader still absent from registry.js, re-verified this run), 10/19 egress-gated. Mined `topic:epub-general` for the unowned safety head "is epub safe" 210/mo kd 20 + in-lane tails ~90; brand-legitimacy tails ("is ebooks basic legit") deliberately not targeted. Provable end-to-end offline: specimen rebuilt with a `<script>` + remote pixel (5,183→5,304 B) still validates clean, epub-to-pdf drops both (5,906 B PDF, all 5 streams searched), text file renamed .epub fails "Not a valid ZIP archive" — three screenshots. No per-reader claims: untestable here, and the post says so. Backups from this pass: job:merge informational tail ~280/mo (merge epub 170 + epub merge 110 — likely /merge-epub enrichment, not a new URL); epub-to-docx informational tail (convert epub to word 110 + epub to doc 170 — check tool-page ownership first, map says /epub-to-docx owns "epub to word")) |
| — | ~~My converted EPUB has no cover — how do I add one?~~ | add cover to epub | How-to | /epub-cover-editor | SHIPPED 2026-09-03 → /blog/add-cover-to-epub (Mode B fallback: no web access this run — proxy 403 on all fetches — and every assigned Sep row 20–25 shipped or gated: 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified this run), 22/23/25 egress-gated (platform claims unverifiable offline), 24 tool-gated (no djvu slug in tools.js), 21 shipped. Mined job:cover cluster from keywords.csv: informational add/change family unowned — add cover to epub 320 kd6 + change cover of epub 50 kd6 + epub add cover 30 + ~15 tails; transactional heads (epub cover converter 1300, changer 880) stay with /epub-cover-editor. Both engine branches proven live this run in real Chromium (post-artifact's channel:'chrome' unavailable — env chromium driven with the same drop/CTA flow): add branch on coverless specimen (5,183→54,226 B, OPF 1,314→1,406 B, cover-image line quoted, chapters byte-identical) and replace branch (JPEG 56,593 B overwrites cover.png in place, OPF untouched — format-mismatch edge documented honestly). Two screenshots + two inspect listings. Backups from this pass: "how to show book cover on kindle" 70 kd12 + big kindle display-cover tail (~30 phrasings × 10–20) — Kindle device-setting claims, egress-gated; "epub cover page" vs cover image distinction 20/mo — too thin alone, folded into this post's limits section. NOTE for engineering, found this run: replaceCover keeps the old extension/media-type when replacing with a different image format — JPEG bytes land under cover.png + image/png; a per-format rename/media-type update would fix it) |
| — | ~~Is there an EPUB to HTML converter? (it is already HTML)~~ | convert epub to html | How-to | /epub-to-txt | SHIPPED 2026-09-06 → /blog/convert-epub-to-html (Mode B fallback: no web access this run — proxy 403 CONNECT on all fetches, re-verified — and every assigned Sep row 20–25 shipped or gated: 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified this run), 22/23/25 egress-gated (platform claims unverifiable offline), 24 tool-gated (no djvu slug in tools.js), 21 shipped. Mined pair:epub-to-html family ~180/mo (epub to html 140 kd23 + how to convert epub to html 20 + online tails); informational phrasing unowned — transactional head reserved for the Tier-2 epub-to-html tool per CONTENT-MACHINE, compress-style split recorded in keyword-map. Proven offline end-to-end: specimen extraction + styled Chromium render of chapter-002.xhtml + quoted XML parse error on a removed h1 close tag + live epub-to-txt 5,183→1,582 B. Backups from this pass: "epub to audiobook" family ~1,100/mo kd 17–33 (scope:audiobook — biggest unowned family, but third-party TTS claims are egress-gated AND the Listen scope is a recorded product decision — needs web access + scope sign-off); merge-informational ~280/mo (job:merge — twice recorded as likely /merge-epub enrichment, not a new URL)) |
| — | ~~I have "an ebook" (format unknown) and need it as a PDF~~ | convert ebook to pdf | How-to | /epub-to-pdf | SHIPPED 2026-09-07 → /blog/convert-ebook-to-pdf (Mode B fallback: no web access this run — proxy 403 CONNECT on all fetches, re-verified — and every assigned Sep row 20–25 shipped or gated: 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified this run), 22/23/25 egress-gated (platform claims unverifiable offline), 24 tool-gated (no djvu slug in tools.js), 21 shipped. Mined the generic ebook→pdf informational family: "how to convert ebook to pdf" 90×3 phrasings + "how to convert an ebook to a pdf" 90 + download-as-pdf tails ~100 (topic:question) with heads "convert ebook to pdf" 390 + "ebook to pdf" 390 (topic:ebook-general) — unowned in keyword-map; the format-router angle showcases the Aug 5 Tier-1 chain tools no post demonstrates yet. Proven offline this run: specimen.epub 5,183→5,906 B (5 pages), comic-2page.cbz 104,129→121,379 B (2 pages, 2 images), and a MOBI hand-built byte-by-byte from specimen.txt (2,111 B, BOOKMOBI at byte 60, parsed by the site's own @lingo-reader parser) → 4,340 B PDF via live /mobi-to-pdf — two done-panel screenshots; wrong-door drop (EPUB on /mobi-to-pdf) fails fast, error quoted verbatim. Backups from this pass: "epub to kepub" 210 + kepub-vs-epub row 38 ~150 (Kobo-dialect mechanism post — partially provable by hand-building the koboSpan transform, but renderer-behaviour claims are egress-gated); "extract epub from website"/"web to epub" ~1,000 family recorded as /html-to-epub enrichment per clusters.csv lane, not a new URL) |
| — | ~~I have a PDF and want it as an ebook~~ | convert pdf to ebook | How-to | /pdf-to-epub | SHIPPED 2026-09-10 → /blog/convert-pdf-to-ebook (Mode B fallback: no web access this run — proxy 403 CONNECT on all fetches, re-verified — and every assigned Sep row 20–25 shipped or gated: 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified this run), 22/23/25 egress-gated (platform claims unverifiable offline), 24 tool-gated (no djvu slug in tools.js), 21 shipped. Mined the reverse of Sep 7's post: pdf→ebook informational family ~1,050/mo (heads pdf to ebook 390 + convert pdf to ebook 210 + format tails 310 in topic:ebook-general; how-to phrasings 140 in topic:question), unowned; transactional stays with /pdf-to-epub. Proven offline: round trip specimen.epub 5,183 B → 5,906 B PDF → 3,453 B EPUB with five chapters collapsed to one "Pages 1–5" section (screenshot + listing); scan wall reproduced on a genuinely image-only 56,132 B PDF built by printing a comic page in Chromium — error quoted verbatim (screenshot); images-dropped worst case 121,379 B comic PDF → 2,610 B EPUB, sole text one stray page number. Backups from this pass: kepub family ~400/mo (matches Tier-3 row 38 — renderer-behaviour claims egress-gated, hand-buildable koboSpan transform only partial proof); "how to use epub files" ~220/mo (dedup-risky vs what-is-an-epub-file, twice recorded). NOTE for engineering, found this run: pdfjs-dist 6.1.200 calls Map.prototype.getOrInsertComputed in pdf.mjs and the worker — absent in Chromium 141 (Oct 2025), so /pdf-to-epub dies with "__privateGet(...).getOrInsertComputed is not a function" on ~1-year-old browsers; this run needed a spec-compliant polyfill prepended to the locally served pdf.js copies (node_modules only, never committed) before the live tool would run in the env's Chromium — consider a polyfill in the tool page or a pdfjs floor check) |
| — | ~~What is an FB2 file (and what conversion keeps)~~ | what is an fb2 file | Formats explained | /fb2-to-epub | SHIPPED 2026-09-11 → /blog/what-is-an-fb2-file (Mode B fallback: no web access this run — proxy 403 CONNECT on all fetches, re-verified — and every assigned Sep row 20–25 shipped or gated: 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified this run), 22/23/25 egress-gated (platform claims unverifiable offline), 24 tool-gated (no djvu slug in tools.js, re-verified), 21 shipped. Mined the fb2 informational family ~300/mo (read fb2 50 + what is a fb2 file 20 + open/read tails ~140 + fb2 vs epub vs mobi 20), unowned in keyword-map — transactional pairs stay with /fb2-to-epub and the monitor lanes. Proven offline end-to-end: hand-built 79,032 B specimen.fb2 from specimen.txt (4 sections, emphasis, notes body, 56,542 B PNG binary = 75,392 base64 chars) → live /fb2-to-epub 57,561 B EPUB, output verified entry-by-entry (metadata carried, emphasis flattened, notes dropped, image byte-identical but cover unflagged), validator pass + malformed-XML error quoted — two screenshots + listings. Backups from this pass: kepub vs epub ~400/mo (row 38 — renderer claims egress-gated, recorded three times now); "how to use epub files" ~220/mo (dedup-risky vs what-is-an-epub-file, thrice recorded). NOTE for engineering, found this run: fb2ToEpub's section scan collects every descendant p — including the p inside the section's own title — so each chapter opens with its heading duplicated as a paragraph; scoping the paragraph query to exclude title would fix it. Also confirmed: FB2 binaries are packed as EPUB resources but nothing re-links or cover-flags them) |
| — | ~~My EPUB downloaded as a .zip file — where is my book?~~ | epub downloaded as zip | Fix it | /epub-validator | SHIPPED 2026-09-20 → /blog/epub-downloaded-as-zip (Mode B mined: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (WebSearch works but kobo/adobe/amazon/w3/reddit CONNECT all 403; only raw.githubusercontent.com fetched 200), 24 tool-gated (no djvu slug in tools.js, re-verified), 21 shipped. Symptom recurrence WebSearch-verified across Windows Central forums, Adobe Digital Editions community, Google Drive help threads, CALI FAQ; feed evidence pair:zip-to-epub 100/mo (zip to epub 90 kd9) monitor lane, no tool planned — blog takes the symptom phrasing, transactional head stays monitor. Proven offline this run: specimen.epub 5,183 B renamed .zip, cmp byte-identical, PK at byte 0 + application/epub+zip at byte 38 quoted from od; renamed back → live /epub-validator "No problems found" (screenshot); scans.zip 96,845 B built from two real PNGs (56,542+47,365) dropped as-is on /cbz-to-epub → 99,793 B EPUB, accept string .cbz,.zip verified in tool-pages.js (screenshot + listing); folder-wrapped 6,379 B renamed .epub fails validator with both landmark errors quoted verbatim (screenshot). Backups from this pass: job:metadata informational family ~310/mo kd 5–8 — DEDUP FAIL recorded: cluster is owned-enrich → /epub-metadata-editor and /blog/edit-an-epub owns the informational depth incl. the Unknown-author case — enrichment only, never a new URL; kindle-highlights family ~400/mo (topic:kindle: kindle highlighters meaning 40 + where-are-my-highlights tails) — egress-gated device-behaviour claims, amazon.com blocked, no device to test) |
| — | ~~My converted ebook shows â€™ / weird symbols instead of apostrophes~~ | weird characters in epub | Fix it | /txt-to-epub | SHIPPED 2026-09-23 → /blog/epub-weird-characters (Mode B pure community mining: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (amazon.com, helpx.adobe.com, w3.org, blog.the-ebook-reader.com, archiveofourown.org all EGRESS_BLOCKED this run), 24 tool-gated (no djvu slug in tools.js, re-verified). Encoding family absent from keywords.csv feeds — recurrence WebSearch-verified (Adobe forums, GitHub trackers, MobileRead-referenced); github.com fetchable again: mkdocs discussion 3329 fetched as the dropped-charset primary source. Both mojibake directions proven on one fixture this session: UTF-8 ’ under a cp1252 declaration → â€™ (real Chromium render), cp1252 0x92 through live /txt-to-epub → U+FFFD everywhere (253 B → 2,778 B, damaged chapter 629 B vs clean 623 B), live validator passes the damaged book — container-level only, code-verified. Four screenshots. Negative result recorded: env Chromium sniffed undeclared UTF-8 correctly, so no browser-default-encoding claims made. Backups from this pass: djvu informational family ~940/mo across topic:question (biggest unowned family, still tool-gated per row 24's SHIP WITH note); row 27 AO3 — see its new overlap note) |
| — | ~~Footnotes pop up on one device but not another / broke after conversion~~ | epub footnotes | Formats explained | /epub-validator | SHIPPED 2026-09-24 → /blog/epub-footnotes (Mode B pure community mining: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (helpx.adobe.com + amazon.com EGRESS_BLOCKED, re-verified; github.com fetchable), 24 tool-gated (no djvu slug in tools.js, re-verified). Footnote family absent from keywords.csv feeds; recurrence WebSearch-verified: 9+ MobileRead threads 2013–2023 ("Epub footnotes not showing as popups", "Footnotes no longer pop up", Kobo pop-up threads) + Adobe InDesign community. Primary sources fetched this run: w3c/epub-specs SSV via raw.githubusercontent (noteref/footnote definitions quoted; endnote deprecated to match DPUB-ARIA 1.1, note replaced by footnote) + kobolabs/epub-spec (pop-up platforms and strongly-recommended epub:type, quoted verbatim). Proven offline this run on one hand-built 3,116 B fixture carrying both wirings: Chromium renders the footnote asides in-flow (screenshot), live /epub-validator passes both wirings (screenshot — container-level only, re-verified in utilities.js this run), live /epub-to-pdf 3,116→4,801 B / 3 pages with note text baked in-flow and 0 link annotations (streams decompressed and counted), live /epub-to-txt 1,048 B with inline ↩ notes and bare-digit markers. No Apple Books/Kindle rendering claims — untestable here, post says so. Backups from this pass: djvu informational family ~940/mo (still tool-gated per row 24's SHIP WITH note); topic:acsm 4,120 cluster (still egress-gated — helpx.adobe.com re-verified blocked this run)) |
| — | ~~Night mode on, book still white / text invisible in dark mode~~ | epub dark mode not working | Fix it | /style-studio | SHIPPED 2026-09-25 → /blog/epub-dark-mode-not-working (Mode B pure community mining: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (helpx.adobe.com + amazon.com EGRESS_BLOCKED, re-verified; raw.githubusercontent + github.com fetchable), 24 tool-gated (no djvu slug in tools.js, re-verified). Dark/night family absent from keywords.csv feeds; recurrence WebSearch-verified: MobileRead "My texts remain black in night mode", Apple Support Communities ePub-CSS-dark-mode thread, Zotero forums, Adobe community. Both failure directions proven on one hand-built 2,759 B fixture in a Chromium night-reader harness (white lock vs half-declared pair vs stylesheet-removed control; computed rgb probes quoted); first live /style-studio blog artifact: fixture driven through the real page (#ss-file + Dusk chip + download event), 3,496 B output verified entry-by-entry — chapter stylesheet links replaced by generated epub-studio.css 1,153 B, old css orphaned in archive (post says so). Primary sources fetched + verbatim-verified via curl: kobolabs/epub-spec CSS background-colors passage + readium-css CSS11 "by any means necessary". No device claims. Backups from this pass: djvu informational family ~940/mo (still tool-gated per row 24's SHIP WITH note); topic:acsm 4,120 cluster (still egress-gated — helpx.adobe.com re-verified blocked this run)) |
| — | ~~Tapping a link in my EPUB does nothing / links broke after converting or merging~~ | epub links not working | Fix it | /epub-validator | SHIPPED 2026-09-26 → /blog/epub-links-not-working (Mode B pure community mining: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (amazon.com + helpx.adobe.com + www.adobe.com blocked, re-verified; github.com HTML pages 403 this run, only raw.githubusercontent fetchable), 24 tool-gated (no djvu slug in tools.js, re-verified). Landing lane checked first per dispatch (6/7, pace 7): sigil-alternative re-skipped — sigil-ebook.com still egress-blocked, comparison fetch-verification impossible. Hyperlink family absent from keywords.csv feeds; recurrence WebSearch-verified: MobileRead t=235496 + t=357045, Calibre bug 920585, Pressbooks forum 2384 (import renames files — the exact mechanism), Adobe InDesign community. Three layers proven on a hand-built 2,731 B linkbook fixture this run: live validator passes the dead body href vs manifest-declared ghost variant erroring verbatim (boundary demo, two screenshots; manifest-only scope code-verified in utilities.js); live /merge-epub → 5,442 B with chapters renamed chapter-001..007, hrefs verbatim → cross-file links dead, same-file/external survive, regenerated nav works, merged book still validates clean (screenshot + audit); live /epub-to-pdf 4,382 B / 3 pages with 0 link annotations and all link text present in decompressed streams. EPUB 3.3 passages fetched via raw.githubusercontent. No device claims. Backups from this pass: djvu informational family ~940/mo (still tool-gated per row 24's SHIP WITH note); topic:acsm 4,120 cluster (still egress-gated — adobe.com re-verified blocked this run)) |
| — | ~~Blank pages between chapters / every other page blank~~ | epub blank pages | Fix it | /epub-to-pdf | SHIPPED 2026-09-28 → /blog/epub-blank-pages (Mode B pure community mining: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (helpx.adobe.com + amazon.com blocked, re-verified; raw.githubusercontent fetchable), 24 tool-gated (no djvu slug in tools.js, re-verified); landing lane at quota 7/7 this run. Blank-page family absent from keywords.csv feeds bar "adobe digital editions blank pages" 20/mo; recurrence WebSearch-verified across 10+ MobileRead threads 2011–2024, Calibre bug 2049962, Adobe InDesign community, Goodreads author groups (launchpad + mobileread egress-blocked — communities named, not linked). Proven this run: hand-built 3,661 B blankbook.epub with 238 B empty blank.xhtml spined-but-not-in-nav → Chromium paged-viewer harness shows the blank screen at the file boundary, 4 screens vs 3 for the clean control (screenshot); consecutive-Heading-1 docx (2,167 B, hand-built) → live /docx-to-epub → 362 B heading-only chapter-001.xhtml, splitHtmlIntoChapters code-verified; live validator passes the blank-page book (screenshot); live /epub-to-pdf collapses the empty file (3 pages / 4,888 B both fixtures, firstBlockOnPage guard code-verified). Honest negative recorded: page-break-before:always collapsed in the harness — reported as second suspect. Backups from this pass: djvu family ~940/mo (still tool-gated per row 24's SHIP WITH note); topic:acsm 4,120 cluster (still egress-gated — helpx.adobe.com re-verified blocked this run)) |
| — | ~~Text is cut off at the edge of the screen / ends of lines missing~~ | epub text cut off | Fix it | /style-studio | SHIPPED 2026-09-29 → /blog/epub-text-cut-off (Mode B pure community mining: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (helpx.adobe.com + amazon.com + adobe.com CONNECT 403, re-verified; raw.githubusercontent fetchable), 24 tool-gated (no djvu slug in tools.js, re-verified); landing lane at quota 7/7 this run. Clipping family absent from keywords.csv feeds; recurrence WebSearch-verified across MobileRead (right-hand-side cut-off, Kobo Aura row-end clipping, kepub word cut-off CSS thread, viewer last-line clipping, Kobo missing bits of text) + Adobe InDesign community caption clipping. Candidate "epub chapters out of order" dedup-FAILED this pass: owned by /blog/epub-table-of-contents-problems (wrong-order is in its title + symptom table) — enrichment only, never a new URL. Proven this run on hand-built 3,751 B cutbook.epub: 360 px Chromium viewer with live layout probes (fixed 600 px body = 264 px of every line hidden; hanging indent first chars at −14 px; breakless URL 222 px hidden), live /style-studio 3,751→4,500 B with book.css links stripped for generated max-width:64ch epub-studio.css (before/after probes 360/360 px, +22 px), honest edge quantified (URL overflow grows to 324 px at larger type — content faults survive restyle; inline style attrs survive, code-verified in apply.js), live /epub-validator passes the clipping book. kobolabs image-dimensions passage fetched + cited. Backups from this pass: djvu family ~940/mo (still tool-gated per row 24's SHIP WITH note); topic:acsm 4,120 cluster (still egress-gated — helpx.adobe.com re-verified blocked this run)) |
| — | ~~Font/size picked in the app's menu doesn't take on this one book~~ | epub font won't change | Fix it | /style-studio | SHIPPED 2026-09-30 → /blog/epub-font-wont-change (Mode B pure community mining: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified this run), 22/23/25 egress-gated (amazon.com + helpx.adobe.com CONNECT blocked, re-verified; raw.githubusercontent fetchable), 24 tool-gated (no djvu slug in tools.js, re-verified); landing lane at quota 7/7 this run. Font-override family absent from keywords.csv feeds; recurrence WebSearch-verified: MobileRead "Why the font won't change in certain epubs" (multi-page) + "Not able to change fonts" + "Change font by editing ePub CSS" + "epub change font calibre", Adobe ADE community "How to change and add fonts in ADE", Goodreads Nook group "Font size varies from book to book". Third of the book-vs-app styling trio (dark mode = colour, text cut off = geometry, this = type). Proven this run on hand-built 3,531 B fontbook.epub (control / linked-css pinned Georgia+10pt / inline 9pt style attrs): Chromium reader harness with weak-injected DejaVu Sans 18px preference — control follows, pinned 13.3333px Georgia, inline 12px Georgia (screenshot + computed probes); forced !important body override flips pinned family but NOT its per-p 10pt size, inline untouched — the half-worked experience quantified; live /style-studio run: Accessible preset (Atkinson Hyperlegible 20px), 3,531→4,245 B, chapter css links swapped for generated 924 B epub-studio.css, old 204 B book.css orphaned (said so), re-harness: control+pinned both 20px Atkinson, inline still Georgia 12px (before/after screenshots + studio panel); honest edges: inline attrs survive restyle (archive-verified), unembedded face falls back on devices without it (embed option named); readium-css CSS19-api fontOverride flag + "by any means necessary" font-size classification fetched via raw.githubusercontent and cited; no device claims. Backups from this pass: djvu family ~940/mo (still tool-gated per row 24's SHIP WITH note); topic:acsm 4,120 cluster (still egress-gated — helpx.adobe.com re-verified blocked this run)) |
| — | ~~Tables in my ebook are cut off / lost their borders after conversion~~ | tables in epub | Typesetting | /docx-to-epub | SHIPPED 2026-10-01 → /blog/tables-in-epub (Mode B pure community mining: every assigned Oct row 26–31 shipped or gated this run — 26/29/31 egress-gated (amazon.com + barnesandnoble.com + help.goodreads.com + reddit.com CONNECT 403, verified this run — platform-claim posts unverifiable offline), 27 information-gain-gated (overlap vs /epub-tools-for-fanfiction-readers, recorded 2026-09-23), 28 enrichment-not-a-URL per its own note, 30 shipped 08-20; landing lane checked first per dispatch (Oct pace 1, count 0) but every Oct row gated: chromebook converter facet ~0 in keywords.csv (verify-volume FAIL — reader facet 390 belongs to the conditional reader variant), comics hub tool-gated (no images-to-cbz in tools.js, re-verified), es rows infra-gated (es landing route template + reader-mode runner strings still pending per CONTENT-MACHINE §4; [...landing].astro renders locale==='en' only, re-verified). Table family absent from keywords.csv feeds; recurrence WebSearch-verified: MobileRead t=223062 + t=343411 + t=240277 + t=139815, Adobe InDesign community, KDP reflowable table guidelines (kdp.amazon.com + mobileread.com egress-blocked — named, not linked); kobolabs/epub-spec Tables passage fetched via raw.githubusercontent, quoted verbatim + cited. Proven this run: hand-built 3,180 B tablebook.epub — 7-col pixel table bottoms out at 493 px min-content at a 360 px viewport, 133 px hidden, last column invisible (screenshot + layout probes) vs 3-col percentage table 324 px, fits; live /docx-to-epub on hand-built 1,718 B tables.docx with declared cell borders → 2,869 B EPUB: <table> markup intact, borders dropped, style.css ships zero table rules, header row arrives as plain td (screenshot + markup quoted — honest own-tool finding); live /epub-to-pdf 3,180→5,605 B / 4 pages, all 49 cells present one-per-line in decompressed streams (htmlToBlocks has no table branch, recurses into cells — code-verified in read.js; same extractor feeds epub-to-txt + epub-to-docx); live /epub-validator passes the clipped book (structure vs readability boundary). ~1,410 words — deliberately shorter than the Sep Fix run, no howTo (principles, not a procedure). Backups from this pass: djvu family ~940/mo (still tool-gated per row 24's SHIP WITH note, no djvu slug in tools.js re-verified); topic:acsm 4,120 cluster (still egress-gated — adobe/amazon CONNECT 403 re-verified this run)) |
| — | ~~Poem converts to prose — stanzas and line breaks lost (recurring on MobileRead + Adobe's InDesign forum)~~ | poetry in epub | Typesetting | /markdown-to-epub | SHIPPED 2026-10-03 → /blog/poetry-in-epub (Mode B pure community mining: every assigned Oct row 26–31 shipped or gated this run — 26/28/29/31 egress-gated (amazon.com, apps.apple.com, barnesandnoble.com, support.apple.com all EGRESS_BLOCKED, re-verified this run), 27 overlap+egress-gated per its own note, 30 shipped. Poetry/verse family absent from keywords.csv feeds; recurrence WebSearch-verified: 6 MobileRead threads + Adobe forum threads on line breaks, stanza export and hanging indents. Four live tool runs: tyger.txt 259 B → 2,731 B with newlines folded; tyger.md backslash breaks → <br/> kept; hand-built tyger.docx w:br → <br/> kept; Enter-per-line variant → <p> per line near-miss; Style Studio Modern run live, 3,361 B download unzipped, <br/> verified; 360 px renders measured. Backups from this pass: ereader-shows-wrong-title/author (dedup-risky vs fix-typo §title/author + fix-my-epub routing), turn-off-justified-text (third book-CSS-vs-app-toggle post in a week — deferred)) |
| — | ~~Margins are huge / the app's margin slider does nothing~~ | epub margins too big | Fix it | /style-studio | SHIPPED 2026-10-02 → /blog/epub-margins-too-big (Mode B pure community mining: every assigned Oct row 26–31 shipped or gated this run — 26/29/31 egress-gated (amazon.com + barnesandnoble.com + support.apple.com + help.goodreads.com + reddit.com + mobileread.com CONNECT all blocked, verified this run), 27 information-gain-gated (overlap vs /epub-tools-for-fanfiction-readers, recorded 2026-09-23), 28 enrichment-not-a-URL per its own note, 30 shipped 08-20; landing lane checked first per dispatch (Oct pace 1, count 0) but every Oct row gated: chromebook converter facet ~0 in keywords.csv (verify-volume FAIL, re-verified), comics hub tool-gated (only cbz-to-epub + cbz-to-pdf in tools.js, no images-to-cbz, re-verified), es rows are tool-page mirrors = data entries in src/data/tool-pages.es.js per landing-backlog §Localization — engineering/agent lane, not this markdown routine, and the es landing ROUTE template is still pending. Margin family absent from keywords.csv feeds; recurrence WebSearch-verified: MobileRead t=77491 + t=324638 + t=127128 + t=120505, calibre-web issue 1526, Ask MetaFilter Nook thread, Adobe reflowable-spacing thread (mobileread.com egress-blocked — named, not linked). Fourth of the book-vs-app styling family. Proven this run on hand-built 3,334 B marginbook.epub (control / four-layer locked / spaced+indented): 360 px Chromium harness with layout probes — control column 344 px vs locked 176 px (body margin 36 + body padding 20 + inner padding 24 + p margin 12 per side, indent 32 on top), app-slider simulation body{margin:0 !important} recovers only 176→248 px, three layers survive (screenshot); live /style-studio run marginbook.epub→margin-book.epub 3,334→4,083 B, chapter links swapped to generated 1,141 B epub-studio.css (max-width:64ch, margin:0 auto, padding:6%, p margin 0), re-harness all chapters 316.8 px with 21.6 px padding (before/after screenshots + studio panel); spaced chapter's double signal (22.4 px gap + 28.8 px indent) normalised to indents-only; live /epub-validator passes the pinned book ""No problems found"" (screenshot); honest edges: orphaned book.css 284 B stays in archive, inline style attrs survive (swap is link-level, code-verified in apply.js), fixed-layout excluded; kobolabs/epub-spec em-margins passage fetched via raw.githubusercontent, quoted verbatim + cited; ~1,360 words, howTo 3 steps, 5 FAQs. Backups from this pass: djvu family ~940/mo (still tool-gated per row 24's SHIP WITH note, no djvu slug in tools.js re-verified); kindle-highlights family ~400/mo (topic:kindle — device-behaviour claims egress-gated, amazon.com blocked re-verified)) |
| — | ~~How do I print an EPUB / print one chapter on paper~~ | print an epub | How-to | /epub-to-pdf | SHIPPED 2026-08-08 → /blog/print-an-epub (Mode B: Aug rows 14/16 shipped, 15/17/18 reader-gated, 19 egress-gated — mined from keyword-research print tail + Quora/forum recurrence). Backup candidates from the same mining pass: "how to use epub files" (~220/mo, check overlap with what-is-an-epub-file first); "how to open epub files" cluster (2.3k+ — reader-gated, same engine gate as rows 15/17/18) |

## Queued from keyword research (2026-08-05)

Volumes from `keyword-research/clusters.csv` (Semrush export, Aug 2026). Every
row re-checks `keyword-map.csv` at write time. Row 11 above ("ebook drm
explained", cluster volume 650) predates this research and stays where it is.

**Schedule (12–15 posts/month = 5–6 rows + 7–9 mined):** Aug 2026 = rows
14–19 (4 posts already shipped Aug 1–5 count toward August's 15) · Sep =
20–25 · Oct = 26–31 · Nov = 32–35 · Dec = 36–39 · thereafter mined +
quarterly-refresh rows. A mined week that matches a numbered row consumes it.
This line is the single source of truth for the publisher routine's month
map — realign here, never in the routine.

| # | Topic | Primary keyword | Volume | Category | Tool CTA | Notes |
|---|---|---|---|---|---|---|
| 14 | ~~What an EPUB file actually is (beginner)~~ | what is an epub file | 8,860 | Formats explained | /epub-to-pdf | SHIPPED 2026-08-06 → /blog/what-is-an-epub-file. CTA changed from /epub-reader at write time: /epub-reader has no engine in src/lib/convert/registry.js — dropping a file errors "This tool is not wired up yet" (reproduced headless this run). Rows 15/17/18/20 + the reader landing variants share this CTA — wire the reader before writing them |
| 15 | Reading EPUB in Apple Books (iPhone/iPad/Mac) | apple books epub | 8,530 | How-to | /epub-reader | Merges apple-books + ibooks clusters; covers AirDrop/Files import |
| 16 | ~~Kindle formats explained (AZW/AZW3/KFX/EPUB)~~ | kindle file format | 10,350 | Formats explained | /azw3-to-epub | SHIPPED 2026-08-07 → /blog/kindle-file-format. DEDUP GATE passed: era reference table + PalmDB container mechanism (hand-built MOBI demo) + magic-byte identification — structure none of send-epub-to-kindle / epub-vs-pdf-vs-mobi / mobi-is-dead has. Category shipped as Kindle per skill's category guide (anything Amazon/Kindle → Kindle). Rows 15/17/18 still gated on the /epub-reader engine (unwired in registry.js as of this run) |
| 17 | Where to get free ebooks legally | free ebooks | 7,100 | Roundup | /epub-reader | KU, Prime Reading, Libby/OverDrive, Gutenberg, Standard Ebooks; strengthens public-domain post; NEVER piracy sources |
| 18 | Google Play Books and EPUB (upload/export) | google play books epub | 6,400 | How-to | /epub-reader | Includes play-books cluster |
| 19 | The ACSM file explained | what is an acsm file | 4,120 | Formats explained | — (informational) | A license file, not the book; Adobe Digital Editions flow; policy: no DRM circumvention. DEDUP GATE vs /blog/ebook-drm-explained (owns the DRM overview; gave acsm one line) — this post is the acsm/ADE specifics only. GATE (recorded 2026-08-08): the post is nearly all Adobe/ADE platform claims and the publisher run's egress proxy blocks all fetches (adobe.com, overdrive, library FAQs all denied) — plus no real .acsm artifact is producible here; write in a session with web access, same class as row 10's gate |
| 20 | Reading EPUB on Kobo | read epub on kobo | 3,990 | How-to | /epub-reader | Kobo reads EPUB natively; transfer routes |
| 21 | ~~How to create an EPUB (step by step)~~ | how to create an epub | 2,890 | How-to | /docx-to-epub | SHIPPED 2026-08-15 → /blog/create-an-epub (Mode B mined match: Aug rows 15/17/18 still reader-gated — /epub-reader engine absent from registry.js, verified this run — and 10/19 still egress-gated, proxy 403 on all fetches; creation family in topic:question feed matched this row per the schedule rule: "how to epub" 90 + "what is the best free ebook creator" 50 + pdf-to-ebook tails. Top mined question "how to save word document as epub" 320 is OWNED by /blog/convert-word-to-epub → refresh candidate, recorded below. Full create loop reproduced live this run with two screenshot artifacts + real structure listing; no external claims needed) |
| 22 | Adobe Digital Editions survival guide | adobe digital editions | 2,240 | How-to | — (informational) | DEDUP GATE vs row 19 — write second, link, don't overlap |

## Tier 2 — queued from cluster sub-mining (2026-08-05)

Second wave, extracted from inside the mega-clusters (`topic:kindle`,
`topic:kindle-app`, `topic:question`, device and app clusters). Same gates.

| # | Topic | Primary keyword | Volume | Category | Tool CTA | Notes |
|---|---|---|---|---|---|---|
| 23 | Kindle app on Mac and PC (install, sideload limits) | kindle app for mac | ~6,000 | How-to | /azw3-to-epub | Merges kindle-app cluster; honest: the app reads store books, not your EPUBs — that's where our tools come in |
| 24 | What is a DjVu file (and what to do with one) | what is djvu | ~800 | Formats explained | /djvu-to-pdf (when live) | SHIP WITH the djvu-to-pdf tool; scanned-book context |
| 25 | Reading PDFs on a Kindle | can i read pdf on kindle | ~700 | How-to | /pdf-to-epub | Send-to-Kindle accepts PDF; reflow vs fixed tradeoff; check overlap with send post first — may become its section |
| 26 | Reading Kindle books on iPad/phone (the app ecosystem) | read kindle books on ipad | ~500 | How-to | — (informational) | Kindle app, not conversion; keeps us the honest guide |
| 27 | AO3 and fanfic EPUBs (the legit download routes) | ao3 download epub | ~250 | How-to | /epub-reader | AO3 exports EPUB natively; NEVER wattpad-scraping instructions (ToS) — policy note in tool-backlog. OVERLAP NOTE (2026-09-23): /epub-tools-for-fanfiction-readers (landing, shipped 2026-09-22) now covers the five download formats, the Download button, the no-cover fact, Send-to-Kindle and the Wattpad stance — a standalone ao3-download post would largely restate it (information-gain gate). Write only as a genuinely distinct angle, or fold remaining tails into the landing; archiveofourown.org also EGRESS_BLOCKED this run |
| 28 | Send-to-Kindle accepted formats (the full table) | send to kindle formats | ~460 across pairs | Reference | /blog/send-epub-to-kindle | ENRICHMENT of the send post (docx/fb2/cbz/html-to-kindle pair demand), not a new URL — decide at write time |
| 29 | Is the Nook still a thing? (state of B&N's ereader) | is nook still supported | ~400 | Editorial | /epub-reader | The mobi-is-dead treatment for Nook; nook cluster is 16.6k but mostly shopping — this is the one editorial angle |
| 30 | ~~Converting EPUB for Apple Pages users~~ | epub to pages | ~170 | How-to | /epub-to-docx | SHIPPED 2026-08-20 → /blog/convert-epub-to-pages (Mode B fallback: no web access this run — proxy 403 on all fetches — and all assigned Aug rows 14–19 shipped or gated: 15/17/18/20 reader-gated (/epub-reader still absent from registry.js, re-verified this run), 19/22 egress-gated. Mined topic:question feed; "how to convert epub to pages" 170/mo kd 26 matched this Tier-2 row, unowned in keyword-map. Chose the EPUB→DOCX→Pages route as a short workflow post, not a tool-page FAQ. Proven live this run: specimen.epub 5,183 B → 9,452 B docx (5 chapter titles → Word Heading 1, 5-item list preserved — screenshot); images-dropped shown first-hand on comic.epub 99,804 B (two PNG scans 56,542+47,365 B) → 8,503 B docx, zero image entries inside. No fabricated Apple citation — Pages-can''t-open-EPUB stated as the searcher''s own observed reality; reading routed honestly to Apple Books, not our unwired /epub-reader. ~1,035 words. Backup from this pass: "how to use epub files" family ~190/mo (kd 35–43) — overlaps what-is-an-epub-file + reader open-intent, dedup-risky; "what is reflowable ebook" 20/mo too thin.) |
| 31 | Apple Books ↔ Kindle (moving between ecosystems) | apple books to kindle | ~70 | How-to | /blog/send-epub-to-kindle | Small but sharp cross-ecosystem intent; Tier 3 unless row 15 runs long |

## Tier 3 — the long tail (signature-mined 2026-08-05)

Deeper cuts from the same research. Lower volume, but each passes the
distinct-intent sniff test and stays in the expertise lane. Write after
Tiers 1–2 or when a mined week matches one.

| # | Topic | Primary keyword | Volume | Category | Tool CTA | Notes |
|---|---|---|---|---|---|---|
| 32 | ~~What is a CBR/CBZ file (comic archives)~~ | what is a cbr file | ~2,900 | Formats explained | /cbz-to-epub | SHIPPED 2026-08-09 → /blog/what-is-a-cbr-file (Mode B: Aug rows 15/17/18 reader-gated — /epub-reader engine still unwired in registry.js, error reproduced headless this run — and 19 egress-gated; mined week matched this Tier 3 row per the schedule rule). Origin-history claims cut rather than cited (egress proxy blocks fetch verification); post is mechanism + first-hand artifacts only |
| 33 | Nook vs Kindle in 2026 | nook vs kindle | ~1,100 | Editorial comparison | /epub-reader | Format lens (EPUB vs AZW), not shopping specs; links row 29 |
| 34 | Moving your Nook library to a Kindle | nook books on kindle | ~1,100 | How-to | /blog/send-epub-to-kindle | DRM-honest: what moves, what doesn't, why |
| 35 | What a Kindle actually is (formats-first beginner) | what does a kindle do | ~1,250 | Formats explained | /blog/send-epub-to-kindle | EXPERTISE GATE: write the ecosystem/formats angle only — no device shopping |
| 36 | Kindle and iCloud don't sync (and what does) | icloud for kindle | ~610 | How-to | — (informational) | Quirky real confusion; Whispersync vs iCloud |
| 37 | ~~Sigil: what it is, when to use it~~ | sigil epub editor | ~600 | Tool guide | /epub-metadata-editor | SHIPPED 2026-09-21 → /blog/sigil-epub-editor (Mode B mined match consumed this row per the schedule rule: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 egress-gated (amazon.com and helpx.adobe.com both EGRESS_BLOCKED this run), 24 tool-gated (no djvu slug in tools.js, re-verified). github.com fetchable again (kepub precedent) un-gated it: Sigil README + releases/latest (2.8.1 current as of Sep 2026) + PageEdit repo fetched as primary sources; sigil-ebook.com blocked — user-guide claims omitted, said so. Shipped as category How-to (row's "Tool guide" is not a schema value). Proven this run: Sigil-class source edit done by hand on specimen.epub (em wrap, chapter 845→854 B, correct repack 5,183→5,189 B, live validator pass — screenshot) vs sloppy unclosed-em variant (Chromium parse error quoted verbatim — screenshot); honest finding, code-verified: our validateEpub never parses chapter XHTML, so the broken file also passes — post reports it. "when Sigil beats us" delivered via the validator-gap section; landing sigil-alternative keeps the comparison head, this post feeds it. Backups from this pass: row 27 AO3 (~250/mo, archiveofourown.org egress unverified); "how to use epub files" ~220/mo (dedup-risky vs what-is-an-epub-file, 5th recording)) |
| 38 | ~~kepub vs EPUB (Kobo's dialect)~~ | kepub vs epub | ~150 | Formats explained | /epub-validator | SHIPPED 2026-09-19 → /blog/kepub-vs-epub (Mode B mined match consumed this row per the schedule rule: every assigned Sep row 20–25 shipped or gated this run — 20 reader-gated (/epub-reader still absent from registry.js engines, re-verified), 22/23/25 still egress-gated (WebSearch works this run but WebFetch is blocked per-domain — adobe/kobo-help/amazon/mobileread all denied; only github.com fetches succeeded, so platform-claim-heavy rows stay unverifiable), 24 tool-gated (no djvu slug in tools.js, re-verified), 21 shipped. The github.com allowance is exactly what un-gated THIS row: kobolabs/epub-spec + pgaskin/kepubify transform.go fetched and quoted as primary sources; renderer feature-list claims (page flip, reading stats) recur in search results but their source (MobileRead wiki) is egress-blocked — omitted, said so. Three mandatory transforms reimplemented on specimen.epub this run (5,183→5,775 B, koboSpan/book-columns/kobostylehacks, counters per document verified against transform.go); output passes /epub-validator live — screenshot. CTA changed from /epub-to-pdf to /epub-validator at write time (topic fit; row 14 precedent). Row's "links row 20 (Kobo)" note NOT satisfiable — row 20 unwritten, no forced link added. Backups this pass: "how to use epub files" ~220/mo (dedup-risky vs what-is-an-epub-file, 4th recording); row 22 ADE (egress-gated until a run can fetch adobe.com) |
| 39 | ~~EPUB 2 vs EPUB 3~~ | epub 2 vs epub 3 | ~90 | Formats explained | /epub-validator | SHIPPED 2026-08-16 → /blog/epub-2-vs-epub-3 (Mode B: Aug rows 15/17/18 still reader-gated — /epub-reader engine absent from registry.js, verified this run — and 10/19 still egress-gated, proxy 403 on all fetches; feed's bigger questions owned/tool-gated: word-to-epub 320 owned, djvu family ~800 waits on the djvu tool per row 24, Pages/Kindle rows unverifiable offline. The one candidate fully provable in-repo: specimen.epub rebuilt as faithful EPUB 2.0 this run, both versions validated live — clean pass vs version warning, two screenshots — nav/NCX quoted from the real archives) |

Folded, not new rows: "add PDF to Apple Books / Play Books" → sections in rows
15/18; "create epub from html/website" → /html-to-epub enrichment; "pdf to
kobo" → row 20 section; "kindle won't open on mac" → row 23 FAQ; "what to do
with an old nook tablet" → row 29 section.

## Mining feeds (Mode B's hunting grounds)

`keyword-research/keywords.csv` filtered by cluster: `topic:kindle` (1,747
kws), `topic:question` (275), `topic:kindle-app` (443), `topic:device-nook`
(924), `brand:app:*` long tails. Weekly Mode B pulls the top unanswered
question from these instead of (or alongside) Reddit mining.

Mode B record (2026-10-04): "combine epub files" written → /blog/combine-epub-files
(full gate/evidence record in keyword-map.csv; every assigned Oct row 26–31
shipped or gated this run, re-verified). Backup recorded: "how to merge cbz
files" 20 + "merge cbz files online" 20 (job:merge tails) — tool-gated, no CBZ
merge slug in tools.js; revisit if one ships.

Mode B record (2026-10-07): "epub justified text" written →
/blog/epub-justified-text (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated, 27 overlap+egress-gated, 28 enrichment-not-a-URL,
30 shipped; landing lane checked first per dispatch (Oct pace 2, count 0)
but all Oct rows gated: chromebook verify-volume FAIL, comics hub
tool-gated, es rows engineering-lane/route-gated). The twice-deferred
turn-off-justified-text candidate, taken after three differently shaped
posts spaced the book-vs-app styling family. Backups recorded: split-epub
informational sibling (job:split 20/mo — still thin); ereader-shows-wrong-
title/author (dedup-risky vs fix-typo + fix-my-epub, re-recorded).

Mode B record (2026-10-09): "epub shows wrong title" written →
/blog/epub-shows-wrong-title (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated (amazon.com, barnesandnoble.com, support.apple.com
EGRESS_BLOCKED), 27 overlap-gated, 28 enrichment-not-a-URL, 30 shipped;
landing lane checked first per dispatch (Oct pace 3, count 0) but all Oct
rows gated: chromebook verify-volume FAIL, comics hub tool-gated (no
images-to-cbz), es rows engineering-lane — tool mirrors live in
tool-pages.es.js and the es landing route template is still absent).
The twice-deferred ereader-shows-wrong-title/author candidate, taken with
its dedup risk resolved by scope: fix-typo-in-published-ebook keeps the
publisher re-upload workflow, this post owns the reader-side symptom and
the born-at-conversion mechanism. Backups recorded: split-epub
informational sibling (MobileRead recurrence re-verified this run across
2014–2024 threads; job:split still ~20/mo — thin); "ebook word count"
(epub-to-txt route gives an exact count; recurrence on literatureandlatte
+ Goodreads this run; family absent from keywords.csv feeds).

Mode B record (2026-10-05): "google docs to epub" written →
/blog/google-docs-to-epub (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/28/29/31 egress-gated, 27 overlap+egress-gated, 30 shipped; landing lane
all gated: chromebook verify-volume FAIL, comics hub tool-gated, es rows
route-gated). Pair:google-docs-to-epub cluster ≈100/mo consumed; the post
dissects a real Docs EPUB export produced this run. Backups recorded:
split-epub informational sibling (job:split 20/mo — deferred, would mirror
combine-epub-files back-to-back); turn-off-justified-text (deferred again,
would be the fourth book-CSS-vs-app-toggle post in 8 days).

Mode B record (2026-10-10): "ebook word count" written →
/blog/ebook-word-count (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated (amazon.com, support.apple.com, barnesandnoble.com
all ENOTFOUND), 27 overlap-gated, 28 enrichment-not-a-URL, 30 shipped;
landing lane checked first per dispatch (Oct pace 3, count 0) but all Oct
rows gated: chromebook verify-volume FAIL, comics hub tool-gated (no
images-to-cbz), es rows engineering-lane/route-gated). The backup recorded
on 2026-10-09, taken with recurrence re-verified this run (Literature &
Latte, MobileRead ×2, LibriVox; the epub-wordcount npm package and ropensci
epubr exist for exactly this question). Backups recorded: split-epub
informational sibling (job:split still ~20/mo — thin, deferred again);
"how to read .cbr files" 40/mo (dedup-risky vs what-is-a-cbr-file's
open-intent coverage — check scope split before writing).

Mode B record (2026-10-11): "epub page breaks" written →
/blog/epub-page-breaks (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated (www.amazon.com, www.barnesandnoble.com ENOTFOUND),
27 overlap-gated, 28 enrichment-not-a-URL, 30 shipped; landing lane checked
first per dispatch (Oct pace 3, count 0) but all Oct rows gated: chromebook
verify-volume FAIL, comics hub tool-gated (no images-to-cbz), es rows
engineering-lane/route-gated). Fresh mine: decade-long MobileRead +
InDesign-community recurrence on chapters not starting on a new page;
consumes the long-deferred split-epub informational sibling (the splitter's
real job and its one-part honest edge are this post's edge section).
Backups recorded: "epub hyphenation" (recurrence verified this run —
MobileRead 2021 hyphens-auto-dead-in-Books/ADE thread + Zotero forums;
dedup-risky vs epub-justified-text, which already owns the justify+hyphens
pairing — scope split would be where-words-break + the lang-attribute
dependency); "how to read .cbr files" 40/mo (dedup-risky vs
what-is-a-cbr-file, re-recorded).

Mode B record (2026-10-12): "epub hyphenation" written →
/blog/epub-hyphenation (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated (www.amazon.com, support.apple.com,
www.barnesandnoble.com CONNECT 403 this run), 27 overlap-gated, 28
enrichment-not-a-URL, 30 shipped; landing lane checked first per dispatch
(Oct pace 3, count 0) but all Oct rows gated: chromebook verify-volume
FAIL (converter facet ~0 in keywords.csv, re-verified), comics hub
tool-gated (no images-to-cbz in tools.js, re-verified), es rows
engineering-lane/route-gated (tool mirrors live in tool-pages.es.js;
src/pages/es/ holds only [slug].astro — no landing route, re-verified)).
The backup recorded on 2026-10-11, taken with its dedup risk resolved by
scope: epub-justified-text keeps alignment and the gap aesthetics, this
post owns where-words-break — the CSS-grant/lang-tag/engine-dictionary
chain, soft hyphens, hyphens:none. Honest negative recorded: env Chromium
ships no hyphenation dictionaries, so the lang-dependency demo stayed
spec-sourced; the dictionary-less engine itself became the reader-side
demo. Backups recorded: "how to read .cbr files" 40/mo (dedup-risky vs
what-is-a-cbr-file, re-recorded); kindle-highlights family ~400/mo
(egress-gated, amazon.com blocked re-verified this run).

Mode B record (2026-10-13): NO PAGE THIS CYCLE — two consecutive dedup
failures, the second caught only after push and reverted. (Gates re-verified
first, all standing: Oct rows 26/29/31 egress-gated — amazon.com,
barnesandnoble.com, support.apple.com, apps.apple.com all CONNECT-blocked
this run; 27 overlap-gated, 28 enrichment-not-a-URL, 30 shipped; landing
lane checked first per dispatch (Oct pace 3, count 0): chromebook
verify-volume FAIL, comics hub tool-gated (no images-to-cbz), es rows
engineering-lane/route-gated, all re-verified.) First pick "epub page
numbers" (recurrence verified: MobileRead 2008–2017 threads + university
library citation FAQs; page-list artifacts built and live-tool-proven)
dedup-FAILED pre-write: owned by /blog/why-page-numbers-dont-exist-in-epub
(2026-06-15), whose map row also owns the kindle-locations family
(owned-enrich) — that ~1,500/mo backup is dead as a new URL too. Second
pick "epubcheck errors" was WRITTEN AND PUSHED as /blog/epubcheck-errors
(fc8b770) before the collision surfaced: /blog/epub-validation-errors-
explained (2026-07-26) already owns the intent — its title is literally
"epubcheck decoded", its FAQ opens with the same RSC-005 question, and its
map notes say so. Reverted in 6d09876 within minutes, same run. COUNTING
NOTE for the dispatcher: `git log --grep="^blog: add"` for October now
counts fc8b770 although it is reverted — subtract 1 from the October
blog_count for the rest of the month (real published Oct count = grep − 1).
PROCESS FIX adopted: the dedup check is `grep -i <keyword stem>` across the
FULL keyword-map.csv (keyword AND notes columns) plus an `ls` of
src/content/blog/ slugs — never an eyeballed head/tail of the map, and
run it before artifacts are built, not after. Salvage recorded: this run's
EPUBCheck 5.2.1 evidence (7 single-fault specimen variants, verbatim
PKG-006/PKG-007/RSC-001/RSC-005×2/RSC-016-cascade output, two honest
passes — undeclared file is USAGE-only with -u, broken fragment link
wholly silent — plus live /epub-validator catches-missing-file /
passes-unclosed-tag contrast screenshots) belongs to
/blog/epub-validation-errors-explained as a refresh: that post decodes
codes from documentation, has zero reproduced runs, and predates
EPUBCheck 5.2.1 — strongest refresh candidate on the board, alongside
convert-word-to-epub below. Also firmly dedup-dead this pass, stop
re-recording: "how to read .cbr files" (what-is-a-cbr-file owns open
intent), "epub to kepub" how-to (kepub-vs-epub carries the conversion
howTo), drop caps (ebook-chapter-openings). Live backups: "epub starts at
wrong place" / start-position-landmarks mechanism (check overlap vs
epub-table-of-contents-problems first); "ebook cover size"
(store-dimension claims egress-gated; kobolabs passage fetchable).

Mode B record (2026-10-14): "epub opens at wrong page" written →
/blog/epub-opens-at-wrong-page (full gate/evidence record in
keyword-map.csv; every assigned Oct row 26–31 shipped or gated this run,
re-verified — 26/29/31 egress-gated (amazon.com, barnesandnoble.com,
support.apple.com, apps.apple.com all CONNECT 403 this run), 27
overlap-gated, 28 enrichment-not-a-URL, 30 shipped; landing lane checked
first per dispatch (Oct pace 4, landing count 0) but all Oct rows gated:
chromebook verify-volume FAIL, comics hub tool-gated (no images-to-cbz,
re-verified), es rows engineering-lane/route-gated (re-verified)). The
2026-10-13 "epub starts at wrong place" live backup, taken with its
overlap check passed by scope: epub-table-of-contents-problems owns the
contents-list-vs-spine drift, this post owns the start-position pin
(landmarks bodymatter / legacy guide / linear). Dedup run per the adopted
process fix (full-map grep + slug ls) BEFORE artifacts. Dispatcher note:
October real published count is now 11 (grep says 12; fc8b770 still
reverted — keep subtracting 1). Backups recorded: "ebook cover size"
(store-dimension claims still egress-gated this run; kobolabs passage
fetchable — partial-proof only); kindle-highlights family ~400/mo
(egress-gated, amazon.com re-verified blocked this run).

Mode B record (2026-10-15): "math in epub" written → /blog/math-in-epub
(full gate/evidence record in keyword-map.csv; every assigned Oct row
26–31 shipped or gated this run, re-verified — 26/29/31 egress-gated
(amazon.com, support.apple.com, barnesandnoble.com all CONNECT 403 this
run), 27 overlap-gated, 28 enrichment-not-a-URL, 30 shipped; landing lane
checked first per dispatch (Oct pace 4, landing count 0) but all Oct rows
gated: chromebook verify-volume FAIL, comics hub tool-gated (no
images-to-cbz, re-verified), es rows engineering-lane/route-gated
([...landing].astro still renders locale==='en' only, re-verified)).
Fresh mine: MathML recurrence on MobileRead (2011 + 2024 threads) +
Adobe InDesign community; math/equation family absent from keywords.csv
feeds entirely. Three-failure structure, all first-hand: OMML silently
dropped by live /docx-to-epub (hand-built math.docx), xmlns stripped by
live /html-to-epub (sanitizeToXhtml regex, code-verified) with Chromium
twin render 37.3 px fraction vs 17 px linear "½→12", reader
fragmentation with mathbook.epub rendering real MathML Core in Chromium
141. Two own-tool faults documented honestly. NOTE for engineering,
found this run: sanitizeToXhtml's blanket xmlns-stripping regex in
to-epub.js breaks any embedded MathML (and would break inline SVG the
same way) — preserving the MathML/SVG namespaces and emitting
properties="mathml" in write.js would make html-to-epub math-clean.
Dispatcher note: October real published count is now 12 (grep says 13;
fc8b770 still reverted — keep subtracting 1). Backups recorded: "epub
paragraph indents / first-line indent" (recurrence verified this run —
MobileRead ×4 + Adobe + Literature & Latte threads; dedup-risky vs the
six-member book-vs-app styling family: margins post already normalised
the gap+indent double signal — needs a scope split that survives the
information-gain gate); "ebook cover size" (store-dimension claims still
egress-gated; kobolabs passage fetchable — partial proof only,
re-recorded).

Mode B record (2026-10-16): "epub paragraph indents" written →
/blog/epub-paragraph-indents (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated (www.amazon.com, support.apple.com,
www.barnesandnoble.com all ENOTFOUND this run), 27 overlap-gated, 28
enrichment-not-a-URL, 30 shipped; landing lane checked first per dispatch
(Oct pace 4, landing count 0) but all Oct rows gated: chromebook
verify-volume FAIL (no convert/pdf+chromebook row in keywords.csv,
re-verified), comics hub tool-gated (no images-to-cbz in tools.js,
re-verified), es rows engineering-lane/route-gated (src/pages/es/ holds
only [slug].astro; [...landing].astro renders locale==='en' only,
re-verified)). The 2026-10-15 "paragraph indents" backup, taken with its
dedup risk resolved by scope: chapter-openings keeps the convention,
line-spacing keeps measure/leading, margins keeps page-edge whitespace —
this post owns the conversion mechanism (whitespace collapsing,
style-vs-character, converter house style, reader defaults). Strong
own-tool finding recorded in the post: docx-to-epub drops w:ind firstLine
but passes literal tabs/spaces through into markup where rendering
collapses them — the properly made indent dies, the "wrong" ones survive
as invisible bytes. Dispatcher note: October real published count is now
13 (grep says 14; fc8b770 still reverted — keep subtracting 1). Backups
recorded: "ebook cover size" (store-dimension claims still egress-gated;
kobolabs passage fetchable — partial proof only, re-recorded); "epub pages
turn the wrong way" / page-progression-direction rtl (fresh candidate,
recurrence NOT yet verified — check before writing; manga/comics angle
would pair with cbz tools).

Mode B record (2026-10-17): "epub right to left" written →
/blog/epub-right-to-left (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated (www.amazon.com, support.apple.com,
www.barnesandnoble.com, archiveofourown.org all CONNECT 403 this run),
27 overlap+egress-gated, 28 enrichment-not-a-URL, 30 shipped; landing
lane checked first per dispatch (Oct pace 4, landing count 0) but all
Oct rows gated: chromebook verify-volume FAIL (converter facet ~0 in
keywords.csv, re-verified), comics hub tool-gated (only cbz-to-pdf +
cbz-to-epub in tools.js, no images-to-cbz, re-verified), es rows
engineering-lane/route-gated (tool mirrors live in tool-pages.es.js,
re-verified)). The 2026-10-16 fresh candidate, taken with its recurrence
check passed this run: MobileRead 2010–2024 (manga scan order, Sony CBZ
page order, Arabic rtl spine ignored, ADE Hebrew), Adobe InDesign
community fixed-layout manga, KDE bug 364682. Own-tool finding recorded
in the post: write.js emits the spine with no page-progression-direction
code path, so every converted comic reads ltr until hand-edited; the
+33-char hand fix proven live end-to-end. Dispatcher note: October real
published count is now 14 (grep says 15; fc8b770 still reverted — keep
subtracting 1). Backups recorded: "ebook cover size" (store-dimension
claims still egress-gated; kobolabs passage fetchable — partial proof
only, re-recorded); kindle-highlights family ~400/mo (egress-gated,
amazon.com re-verified blocked this run).

Mode B record (2026-10-27): "epub images sideways" written →
/blog/epub-images-sideways (full gate/evidence record in keyword-map.csv;
every assigned Oct row 26–31 shipped or gated this run, re-verified —
26/29/31 egress-gated (www.amazon.com, support.apple.com,
www.barnesandnoble.com, apps.apple.com all connection-refused via proxy
this run), 27 overlap-gated, 28 enrichment-not-a-URL, 30 shipped; landing
lane checked first per dispatch (Oct pace 7, landing count 0) but all Oct
rows gated: chromebook verify-volume FAIL (converter facet ~0 in
keywords.csv, re-verified), comics hub tool-gated (no images-to-cbz in
tools.js, re-verified), es rows engineering-lane/route-gated (src/pages/es/
holds only [slug].astro, re-verified)). Fresh mine: MobileRead
image-saved-sideways + landscape-chart + Kobo CBZ manga threads,
WebSearch-verified; scope split recorded — images-not-showing owns missing,
right-to-left owns page direction, this URL owns single-image orientation.
Own-tool finding recorded in the post: /epub-compressor bakes EXIF
orientation into pixels as a side effect (createImageBitmap honours the
flag, canvas re-encode drops it) while /epub-to-pdf hands jsPDF raw bytes
and reproduces the sideways symptom — both proven live on one hand-built
EXIF-6 fixture. Dispatcher note: October real published count is now 15
(grep says 16; fc8b770 still reverted — keep subtracting 1) — OCTOBER BLOG
QUOTA REACHED, blog lane closed until Nov 1. Backups recorded: "emoji in
ebooks" (recurrence WebSearch-verified this run — MobileRead Kobo
empty-box threads + a LibreOffice emoji-blank-in-PDF bug; font-coverage
mechanism partially provable offline, device claims egress-gated); "epub
series metadata" (dedup-risky vs the 2026-09-20 owned-enrich job:metadata
verdict — needs a recorded scope split (series-on-device vs title/author
editing) before it can be a URL).

Mode B record (2026-11-01): "epub emoji not showing" written →
/blog/epub-emoji-not-showing (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run — 32 shipped
2026-08-09; 33 reader-gated (/epub-reader still absent from registry.js
engines, re-verified) + egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 via proxy this run — the current-state
editorial comparison is unverifiable); 34 egress-gated (B&N/Nook export and
DRM claims unverifiable, barnesandnoble.com blocked); 35 egress-gated
(amazon.com blocked) + information-gain-risky vs kindle-file-format +
send-epub-to-kindle + /kindle-format-guide; landing lane checked first per
dispatch (Nov pace 1, landing count 0) but all Nov rows gated: djvu a pdf
tool-gated (no djvu slug in tools.js, re-verified), next-locale decision
needs es GSC data (not a publishable page), refresh rows are not
landing-add pages). The 2026-10-27 emoji backup taken with recurrence
re-verified this run (MobileRead Kobo empty-box + KOReader AppleColorEmoji
+ Readest-vs-KOReader threads; Adobe community CJK siblings); scope split
recorded — epub-weird-characters owns encoding mojibake, this URL owns
glyph coverage. Unicode ages fetch-verified from unicode-org/unicodetools
DerivedAge.txt via raw.githubusercontent (unicode.org ENOTFOUND this run).
Own-tool finding recorded in the post: epub-to-pdf leaks non-WinAnsi
characters as UTF-16 code-unit bytes through built-in Helvetica (☺ → "&:",
😀 → "Ø=Þ") — range check or fallback font would fix. Backups recorded:
"epub series metadata" (still dedup-risky vs the 2026-09-20 owned-enrich
job:metadata verdict — needs a recorded scope split (series-on-device vs
title/author editing) before it can be a URL); "ebook cover size"
(store-dimension claims still egress-gated; kobolabs passage fetchable —
partial proof only, re-recorded).

Mode B record (2026-11-02): "epub series metadata" written →
/blog/epub-series-metadata (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run — 32 shipped
2026-08-09; 33 reader-gated (/epub-reader absent from registry.js engines,
re-verified) + egress-gated (www.amazon.com and www.barnesandnoble.com
ENOTFOUND this run); 34/35 egress-gated (same hosts); landing lane checked
first per dispatch (Nov pace 1, landing count 0) but all Nov rows gated:
djvu a pdf tool-gated (no djvu slug in tools.js, re-verified), next-locale
decision needs es GSC data (not a publishable page), refresh rows are not
landing-add pages). The 2026-10-27 "epub series metadata" backup taken with
its dedup risk resolved by the recorded scope split: the 2026-09-20
owned-enrich job:metadata verdict keeps general metadata editing
(/epub-metadata-editor + /blog/edit-an-epub), epub-shows-wrong-title keeps
the title/author symptom — this URL owns series grouping (two conventions,
device parsing, group-position). Recurrence re-verified this run (decade of
MobileRead sideload-series threads). Own-tool proof: converter output born
series-less (write.js has no collection path), metadata editor preserves
but cannot write series (4-field form, retitle diff = one line). Primary
sources all GitHub-fetchable this run: w3c vocab/meta-property, calibre
opf2.py, NickelSeries README. Backups recorded: "ebook cover size"
(store-dimension claims still egress-gated; kobolabs passage fetchable —
partial proof only, re-recorded); turn-off-justified-text family fully
consumed (epub-justified-text shipped 10-07 — stop re-recording).

Mode B record (2026-11-03): "epub language" written → /blog/epub-language
(full gate/evidence record in keyword-map.csv; every assigned Nov row 32–35
shipped or gated this run — 32 shipped 2026-08-09; 33 reader-gated
(/epub-reader absent from registry.js engines, re-verified) + egress-gated
(www.amazon.com and www.barnesandnoble.com CONNECT 000 via proxy this run);
34/35 egress-gated (same hosts); landing lane checked first per dispatch
(Nov pace 1, landing count 0) but all Nov rows gated: djvu a pdf tool-gated
(no djvu slug in tools.js, re-verified), next-locale decision needs es GSC
data (not a publishable page), refresh rows are not landing-add pages).
Fresh mine: wrong-dictionary/wrong-language recurrence WebSearch-verified
(MobileRead UND-breaks-iBooks + Kobo-labels-English-as-Dutch +
Polish-gets-English-hyphenation threads, Calibre tracker
language-from-system-default bug, Literature & Latte, Adobe InDesign
community). Scope split recorded: epub-hyphenation keeps where-words-break,
this URL owns the declaration — dc:language + chapter xml:lang, the consumer
set, converter-born mislabelling, the one-field fix. Own-tool findings
recorded in the post: all six no-metadata converters default to 'en' with no
language picker, and htmlToEpub drops the source's own <html lang>; fb2/mobi
carry language through. Backups recorded: ebook cover size (store-dimension
claims still egress-gated; kobolabs passage fetchable — partial proof only,
re-recorded); epub chapter heading duplicated (fb2ToEpub title-paragraph
own-bug angle per row 23's engineering note + 2010 Kobo TOC-duplication
thread — recurrence thin, re-verify before writing).

Mode B record (2026-11-04): "epub chapter title duplicated" written →
/blog/epub-chapter-title-duplicated (full gate/evidence record in
keyword-map.csv; every assigned Nov row 32–35 shipped or gated this run —
32 shipped 2026-08-09; 33 reader-gated (/epub-reader absent from
registry.js engines, re-verified) + egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 via proxy this run); 34/35 egress-gated
(same hosts); landing lane checked first per dispatch (Nov pace 1, landing
count 0) but all Nov rows gated: djvu a pdf tool-gated (no djvu slug in
tools.js, re-verified), next-locale decision needs es GSC data (not a
publishable page), refresh rows are not landing-add pages). The 2026-11-03
backup taken with its thin-recurrence doubt resolved: MobileRead GitBook
double-h1, Literature & Latte ePub3 title-twice, Pleco duplicated-chapters
and Adobe InDesign threads found via WebSearch this run. Scope split
recorded: what-is-an-fb2-file keeps the format tour (it logged the
title-repeat as cosmetic), epub-table-of-contents-problems keeps nav/NCX
doubles, this URL owns the body-text double. Own-tool proof: hand-built
schema-valid dupbook.fb2 (xmllint vs official gribuser/fb2 XSD) through
live /fb2-to-epub — every h1 repeated as its first paragraph AND both
nested sections emitted twice; validator passes the doubled book;
/epub-to-txt dump as the diagnostic. Engineering note in keyword-map: the
two fb2ToEpub faults are isolated and fixture-reproducible. Backups
recorded: "ebook cover size" (store-dimension claims still egress-gated —
kdp.amazon.com, help.kobo.com, itunespartner.apple.com all CONNECT 000
re-verified this run; kobolabs passage fetchable — partial proof only,
re-recorded); "conversion changed my chapter order/running titles in PDF"
family (seen on Calibre launchpad this run — recurrence NOT yet verified
beyond two bug reports, check before writing).

Mode B record (2026-11-05): "epub author sort" written →
/blog/epub-author-sort (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run — 32 shipped
2026-08-09; 33 reader-gated (/epub-reader absent from registry.js
engines, re-verified) + egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 via proxy this run); 34/35
egress-gated (same hosts); landing lane checked first per dispatch (Nov
pace 2, landing count 0) but all Nov rows gated: djvu a pdf tool-gated
(no djvu slug in tools.js, re-verified), next-locale decision needs es
GSC data (not a publishable page), refresh rows are not landing-add
pages). Fresh mine: author-sort family absent from keywords.csv feeds;
recurrence WebSearch-verified this run (MobileRead 2010–2025: file-as
reader threads, Fire HD first-name sorting, Kobo-parses-author-field +
plugboard workaround, 2025 Kindle-update author_sort-comma thread).
Scope split recorded: epub-shows-wrong-title keeps the wrong display
name (its body carves out sort-order refinements), epub-series-metadata
keeps series grouping — this URL owns alphabetical filing (dc:creator
vs file-as, both conventions, the drift trap). Own-tool proof all live:
born-bare dc:creator with no id (write.js), one-line editor diff,
hand-added keys validate, and the editor rename that leaves both keys
stale. The 2026-11-04 "chapter order/running titles in PDF" backup
checked this run and stays unverified: WebSearch found one Calibre bug
(2035338, Fix Released) and no matching forum recurrence — dropped
rather than re-recorded unless new evidence surfaces. Backups recorded:
"ebook cover size" (store-dimension claims still egress-gated —
kdp.amazon.com, help.kobo.com, itunespartner.apple.com all CONNECT 000
re-verified this run; kobolabs passage fetchable — partial proof only,
re-recorded); "epub title sort / articles (The/A) filing under T"
(same file-as mechanism on dc:title — likely too thin alone after this
post; fold into a refresh of this URL if demand shows).

Mode B record (2026-11-06): "epub scene breaks" written →
/blog/epub-scene-breaks (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run — 32 shipped
2026-08-09; 33 reader-gated (/epub-reader absent from registry.js
engines, re-verified) + egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 403 via proxy this run); 34/35
egress-gated (same hosts); landing lane checked first per dispatch (Nov
pace 2, landing count 0) but all Nov rows gated: djvu a pdf tool-gated
(no djvu slug in tools.js, re-verified), next-locale decision needs es
GSC data (not a publishable page), refresh rows are not landing-add
pages). Fresh mine: scene/section-break family absent from keywords.csv
feeds; recurrence WebSearch-verified this run (MobileRead
remove-spacing/section-break threads + PDF-conversion asterisk-eating
thread, Literature & Latte Scrivener MultiMarkdown-eats-asterisks +
accessible-section-breaks threads, Storyist scene-break thread, KDP
blank-line reports). Scope split recorded: epub-page-breaks keeps
forcing new pages, ebook-chapter-openings keeps opening conventions,
epub-paragraph-indents keeps indents, poetry-in-epub keeps verse line
folding — this URL owns the separator itself at three depths
(whitespace/characters/markup). Own-tool proof all live: blank-line
break erased by /txt-to-epub while '* * *' survives, markdown '***' →
real <hr/>, docx empty para dropped (mammoth default code-verified),
and the round-trip finding — /epub-to-txt deletes <hr/> breaks
(htmlToBlocks keeps text-bearing blocks only; reported as our own
limitation in the post). whatwg hr definition + commonmark
thematic-break rule fetched via raw.githubusercontent. Backups
recorded: "epub italics lost after conversion" (recurrence verified —
MobileRead 2010–2014 span-vs-em threads, Kobo firmware threads — but
dedup-risky vs epub-embedded-fonts-not-working's faux-bold/italic
coverage; needs a clean scope split before writing); "epub drop caps"
(recurrence verified 2009–2024 MobileRead but the complaint set is
device-behaviour-heavy — Kobo page-split, K3 bugs — and those claims
are egress-gated; partial browser-mechanism proof only).

Mode B record (2026-11-07): "epub italics lost" written →
/blog/epub-italics-lost (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run — 32 shipped
2026-08-09; 33 reader-gated (/epub-reader absent from registry.js
engines, re-verified) + egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 via proxy this run); 34/35
egress-gated (same hosts); landing lane checked first per dispatch (Nov
pace 2, landing count 0) but all Nov rows gated: djvu a pdf tool-gated
(no djvu slug in tools.js, re-verified), next-locale decision needs es
GSC data (not a publishable page), refresh rows are not landing-add
pages). The 2026-11-06 "italics lost after conversion" backup taken
with its dedup risk resolved by scope: epub-embedded-fonts-not-working
keeps font-file/faux-italic rendering on Kindle, epub-font-wont-change
keeps the reader-side override — this URL owns the emphasis markup
vanishing in conversion (semantic tag vs classed span vs no-channel
formats). Recurrence re-verified this run (MobileRead span-vs-em +
inline-emphasis-dropped threads, 2010–2019). Own-tool proof all live:
four-italics html fixture through /html-to-epub (em+i survive, spans
stripped — sanitizeToXhtml class/style removal code-verified),
hand-built fb2 through /fb2-to-epub (<emphasis>+<strong> flattened —
reported as our fault), hand-built docx through /docx-to-epub (<em>
intact, mammoth default cited), validator passes the stripped book.
"epub drop caps" backup DROPPED from the board — recorded dedup-dead
2026-10-13 (ebook-chapter-openings owns it); stop re-recording. Backups
recorded: "ebook cover size" (store-dimension claims still egress-gated
— kdp/kobo/apple hosts blocked re-verified this run; kobolabs passage
fetchable — partial proof only, re-recorded); "epub italics lost on
Kindle specifically" folded into this URL's scope, not a sibling.

Mode B record (2026-11-08): "epub images blurry" written →
/blog/epub-images-blurry (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run — 32 shipped
2026-08-09; 33 reader-gated (/epub-reader absent from registry.js
engines, re-verified) + egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 this run); 34/35 egress-gated (same
hosts); landing lane checked first per dispatch (Nov pace 2, landing
count 0) but all Nov rows gated: djvu a pdf tool-gated (no djvu slug in
tools.js, re-verified), next-locale decision needs es GSC data (not a
publishable page), refresh rows are not landing-add pages). Fresh mine:
blurry/pixelated-after-conversion recurrence WebSearch-verified
(MobileRead 2013–2025: Calibre default-profile downscaling of Word
figures, Tablet-profile workaround, KindleGen blocky images, Kobo kepub
pixelation). Scope split recorded: reduce-epub-file-size owns deliberate
shrinking, images-not-showing owns missing, images-sideways owns
orientation — this URL owns unintended quality loss. Calibre
RescaleImages + profile caps fetch-verified from the calibre repo via
raw.githubusercontent. Own-tool proof live: 2400×3200 PNG diagram →
Balanced = 1400×1867 JPEG under the old .png name (media-type mismatch,
engineering note recorded), Light = keeps-original guard proven.
Backups recorded: "epub alt text" (fresh accessibility territory —
L&L alt-text thread + KDP's new "Are your images accessible?" question
+ 2024 open-access study of missing alt text; converter-audit angle is
provable with our own tools and w3c/epub-specs a11y passages are
raw-fetchable; recurrence modest, re-verify before writing); "ebook
cover size" (store-dimension claims still egress-gated; kobolabs
passage fetchable — partial proof only, re-recorded).

Mode B record (2026-11-09): "epub alt text" written → /blog/epub-alt-text
(full gate/evidence record in keyword-map.csv; every assigned Nov row 32–35
shipped or gated this run — 32 shipped 2026-08-09; 33 reader-gated
(/epub-reader absent from registry.js engines, re-verified) + egress-gated
(www.amazon.com and www.barnesandnoble.com CONNECT 000 via proxy this run);
34/35 egress-gated (same hosts); landing lane checked first per dispatch
(Nov pace 3, landing count 0) but all Nov rows gated: djvu a pdf tool-gated
(no djvu slug in tools.js, re-verified), next-locale decision needs es GSC
data (not a publishable page), refresh rows are not landing-add pages).
The 2026-11-08 alt-text backup taken with recurrence re-verified this run
(Literature & Latte compile threads ×2 incl. feature request, MobileRead
missing-alt/ImageAltGen/is-alt-read threads, Adobe InDesign community);
KDP question CUT — kdp.amazon.com + indieauthormagazine.com both blocked,
no secondhand citation. Scope split recorded: images-not-showing owns
missing, images-blurry owns quality, images-sideways owns orientation —
this URL owns the description layer. Own-tool proof live: hand-built
altbook.docx descr → alt verbatim through /docx-to-epub (undescribed image
ships with NO alt at all), /markdown-to-epub keeps alt + alt='' but packs
no images (own limitation, doubles as the fallback-render demo),
/epub-to-docx round trip drops images+alt (htmlToBlocks keeps src only,
code-verified), validator passes the missing-alt book, /cbz-to-epub emits
alt="Page N". EPUBCheck 5.2.1 downloaded but execution denied by env
policy — no EPUBCheck claims. Backups recorded: "ebook cover size"
(store-dimension claims still egress-gated — kdp/kobo/apple hosts blocked,
re-verified this run; kobolabs passage fetchable — partial proof only,
re-recorded); "epub table of contents levels / nested TOC" (fresh candidate
seen in this run's L&L results — recurrence NOT yet verified, check
overlap vs epub-table-of-contents-problems before writing).

Mode B record (2026-11-10): "epub nested table of contents" written →
/blog/epub-nested-table-of-contents (full gate/evidence record in
keyword-map.csv; every assigned Nov row 32–35 shipped or gated this run —
32 shipped 2026-08-09; 33 reader-gated (/epub-reader absent from
registry.js engines, re-verified) + egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 via proxy this run); 34/35 egress-gated
(same hosts); landing lane checked first per dispatch (Nov pace 3, landing
count 0) but all Nov rows gated: djvu a pdf tool-gated (no djvu slug in
tools.js, re-verified), next-locale decision needs es GSC data (not a
publishable page), refresh rows are not landing-add pages). The 2026-11-09
nested-TOC backup taken with recurrence verified this run (MobileRead
2010–2023 Apple Books/Kobo/PW4/Nook threads, Literature & Latte flat-TOC
compile option, InDesignSecrets) and its overlap check passed by scope:
epub-table-of-contents-problems keeps broken/drifted flat TOCs and routes
nesting away as an edge — this URL owns hierarchy/depth. Core finding
proven live: regeneration flattens file-level entries but DELETES
anchor-level ones (merge run, nav quoted; born-flat docx run; write.js
no-sublist path code-verified). Backups recorded: "ebook cover size"
(store-dimension claims still egress-gated — kdp.amazon.com, help.kobo.com,
itunespartner.apple.com all CONNECT 000 re-verified this run; kobolabs
passage fetchable — partial proof only, re-recorded); "epub landmarks /
go-to menu missing" (landmarks nav single-ol + bodymatter mechanism —
adjacent to epub-opens-at-wrong-page's recorded landmarks scope, needs a
clean split + recurrence check before writing).

Mode B record (2026-11-11): "epub smart quotes" written →
/blog/epub-smart-quotes (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run, re-verified —
32 shipped 2026-08-09; 33 reader-gated (/epub-reader absent from
registry.js engines, re-verified) + egress-gated; 34/35 egress-gated
(www.amazon.com and www.barnesandnoble.com CONNECT 000 this run);
landing lane checked first per dispatch (Nov pace 3, landing count 0)
but all Nov rows gated: djvu a pdf tool-gated (no djvu slug in tools.js,
re-verified), next-locale decision needs es GSC data (not a publishable
page), refresh rows are not landing-add pages). Fresh mine: straight-vs-
curly recurrence verified across MobileRead 2009–2023 (Smarten/UnSmarten
confusion, mixed-quote books, Supernote reader unsmartening) + DocBook
list; scope split vs epub-weird-characters clean — that URL owns byte
damage, this one owns shape choice. One passage typed four ways through
three live converters, live merge produces the mixed book, validator
passes it; Calibre smarten/unsmarten help strings + SmartyPants
leading-apostrophe caveat fetched and quoted. The 2026-11-10 "epub
landmarks / go-to menu" backup was checked first and dropped this run:
epub-opens-at-wrong-page already owns the landmarks/guide mechanism (16
mentions) and the remaining Go To-menu angle is device-behaviour claims,
egress-gated — recorded as dedup-dead, stop re-recording. Backups
recorded: "ebook cover size" (store-dimension claims still egress-gated;
kobolabs passage fetchable — partial proof only, re-recorded); "epub
index / back-of-book index" checked this run — recurrence is real
(InDesign community, CreativePro, Jan Wright scripts) but the pain is
InDesign-export-specific (not reproducible here) and the link-breakage
mechanism is owned by epub-links-not-working — information-gain FAIL as
a standalone, revisit only with a genuinely distinct angle.

Mode B record (2026-11-12): "lists in epub" written → /blog/lists-in-epub
(full gate/evidence record in keyword-map.csv; every assigned Nov row 32–35
shipped or gated this run, re-verified — 32 shipped 2026-08-09; 33
reader-gated (/epub-reader absent from registry.js engines, re-verified) +
egress-gated; 34/35 egress-gated (www.amazon.com and www.barnesandnoble.com
CONNECT-rejected via proxy this run); landing lane checked first per
dispatch (Nov pace 3, landing count 0) but all Nov rows gated: djvu a pdf
tool-gated (no djvu slug in tools.js, re-verified), next-locale decision
needs es GSC data (not a publishable page), refresh rows are not
landing-add pages). Fresh mine: list/bullet family absent from keywords.csv
feeds; recurrence WebSearch-verified — MobileRead 2011–2020 (vanished
bullets blamed on unsupported list CSS, double bullets after Calibre
conversion, numbering cannot resume after interruption), Literature & Latte
"Bulleted List Snafu", LibreOffice bug 131513, InDesign hard-coded-numbers
writeup (all hosts egress-blocked — named, not linked). Scope split:
tables-in-epub keeps tables, poetry keeps verse lines, scene-breaks keeps
separators, paragraph-indents keeps indents — this URL owns ul/ol/li and
generated markers. Core proof live: packing.md → /markdown-to-epub with
nested ul + ol + ol start="4", body's only digit is the start attribute
(render screenshot); lists.docx (real numbering.xml) → /docx-to-epub keeps
ul AND ol; typed-list.txt → /txt-to-epub folds items into run-on
paragraphs; round trips lose numbering in all three exporters (txt/docx/pdf
— own-tool limitation reported, htmlToBlocks engineering note recorded in
keyword-map). Backups recorded: "epub file got bigger after editing"
(MobileRead recurrence seen this run — calibre bookmark file, embedded
fonts, image growth; needs a scope split vs reduce-epub-file-size before it
can be a URL); "ebook cover size" (store-dimension claims still
egress-gated; kobolabs passage fetchable — partial proof only,
re-recorded).

Mode B record (2026-11-13): "epub file size increased" written →
/blog/epub-file-size-increased (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run, re-verified — 32
shipped 2026-08-09; 33 reader-gated (/epub-reader absent from registry.js
engines, re-verified) + egress-gated; 34/35 egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 via curl this run); landing lane checked
first per dispatch (Nov pace 4, landing count 0) but all Nov rows gated:
djvu a pdf tool-gated (no djvu slug in tools.js, re-verified), next-locale
decision needs es GSC data (not a publishable page), refresh rows are not
landing-add pages). The 2026-11-12 "epub file got bigger after editing"
backup taken with recurrence re-verified this run (MobileRead 2010–2026:
stored reading position, cover doubling, GIF→JPEG re-encode, 820KB→2.6MB
accidental Arial embed, Apr 2026 14MB→140MB thread; Calibre Launchpad) and
its scope split recorded: reduce-epub-file-size keeps deliberate shrinking,
epub-images-blurry keeps quality loss — this URL owns unintended growth.
Three growth mechanisms proven live on specimen.epub: metadata-editor
one-field edit +10 B with the zipOut mimetype-deflation fault surfaced
honestly (spec MUST NOT quote fetched), Style Studio font embed 5,183→23,001
B itemised to the byte incl. the orphaned style.css, stored-vs-deflate
repack spread 8,460 vs 5,183 B on identical content; grown book passes the
live validator. w3c epub33 core + calibre bookmarks.py fetched as primary
sources (blob links). Backups recorded: "ebook cover size" (store-dimension
claims still egress-gated — amazon/B&N re-verified blocked this run;
kobolabs passage fetchable — partial proof only, re-recorded); "epub title
sort / articles (The/A) filing under T" (recorded 2026-11-05 as likely too
thin alone — fold into an epub-author-sort refresh if demand shows, not a
new URL without fresh evidence).

Mode B record (2026-11-14): "epub cover shows twice" written →
/blog/epub-cover-shows-twice (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run, re-verified — 32
shipped 2026-08-09; 33 reader-gated (/epub-reader absent from registry.js
engines, re-verified) + egress-gated; 34/35 egress-gated (www.amazon.com and
www.barnesandnoble.com CONNECT 000 via curl this run); landing lane checked
first per dispatch (Nov pace 4, landing count 0) but all Nov rows gated:
djvu a pdf tool-gated (no djvu slug in tools.js, re-verified), next-locale
decision needs es GSC data (not a publishable page), refresh rows are not
landing-add pages). Fresh mine: duplicate-cover recurrence WebSearch-verified
— MobileRead 2010–2017 threads (titlepage.xhtml inserted ahead of an
unrecognised first-page cover), Adobe InDesign community "epub duplicate
cover image", Calibre Launchpad CBZ remove-first-image bug (launchpad +
mobileread + github.com HTML all egress-blocked this run — named, not
linked; raw.githubusercontent fetchable). Scope split: cover-not-showing
owns the absent cover, add-cover owns the workflow, file-size-increased
owns byte growth — this URL owns the cover rendered twice (flag + spine
titlepage + reader synthesis). Hand-built doublecover/onecover pair in a
Chromium flag-honouring harness, live cbz-to-epub OPF quoted (own-tool
instance of the Calibre class, engineering note in keyword-map), live
validator pass, live epub-to-pdf 1-image/4-page contrast. Backups recorded:
"epub text not selectable / can't search" (recurrence seen this run —
Zotero forums iOS selection bug + Adobe community fixed-layout search +
ebooks.com support page; mechanism = image-only pages, needs a scope split
vs convert-pdf-to-ebook's scan wall before it can be a URL); "ebook cover
size" (store-dimension claims still egress-gated — amazon/B&N re-verified
blocked this run; kobolabs passage fetchable — partial proof only,
re-recorded).

Mode B record (2026-11-15): "epub text not selectable" written →
/blog/epub-text-not-selectable (full gate/evidence record in keyword-map.csv;
every assigned Nov row 32–35 shipped or gated this run, re-verified — 32
shipped 2026-08-09; 33 reader-gated (/epub-reader absent from registry.js
engines, re-verified) + egress-gated; 34/35 egress-gated (www.amazon.com,
www.barnesandnoble.com, apps.apple.com, support.apple.com all ENOTFOUND via
proxy this run); landing lane checked first per dispatch (Nov pace 4, landing
count 0) but all Nov rows gated: djvu a pdf tool-gated (no djvu slug in
tools.js, re-verified), next-locale decision needs es GSC data (not a
publishable page), refresh rows are not landing-add pages). The 2026-11-14
"epub text not selectable / can't search" backup taken with recurrence
re-verified this run (Zotero forums iOS selection bug + in-text search
glitch, Adobe ADE cannot-select + fixed-layout search threads +
Google-Books-PDF images-without-text answer, Apple discussions, MobileRead —
forum hosts egress-blocked, named not linked) and its scope split recorded:
convert-pdf-to-ebook keeps the input-side scan wall, fixed-layout keeps
layout rendering — this URL owns the reader-side symptom and the
pages-are-pictures mechanism. Proven live: comic.epub 99,804 B → 26 B txt
(all metadata), specimen 5,183 B → 1,582 B contrast, Chromium select-all 0
vs 482 chars side-by-side, validator passes the image book; WCAG
images-of-text fetched + cited. Backups recorded: "ebook cover size"
(store-dimension claims still egress-gated — amazon/B&N/apps.apple all
blocked this run; kobolabs passage fetchable — partial proof only,
re-recorded); "epub drop caps / first letter huge or missing" (seen in
passing on InDesign community this run while verifying selection threads —
recurrence NOT yet established, verify before writing).

Mode B record (2026-12-01): "password protect epub" written →
/blog/password-protect-epub (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run — 37/38/39 shipped;
36 (icloud for kindle) egress-gated: all-platform-claims post,
www.amazon.com + support.apple.com + www.barnesandnoble.com CONNECT 000 via
curl this run; landing lane checked first per dispatch (Dec pace 1, landing
count 0) but no concrete Dec landing row exists — schedule says "next
locale + quarterly-refresh supply": next-locale decision needs es GSC data
(not a publishable page), refresh rows are not landing-add pages, djvu a
pdf still tool-gated (no djvu slug in tools.js, re-verified), es rows
engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). The 2026-11-15 "epub drop caps" backup dedup-FAILED this
run: /blog/ebook-chapter-openings (live 2026-05-04) owns drop caps in its
title, two h2s and an FAQ — enrichment only, never a new URL. Fresh mine
instead: author-side "can I lock my EPUB" question, recurrence
WebSearch-verified (MobileRead zip-password thread, Adobe InDesign
community ×3, old IDPF guidance; SERP owned by DRM-vendor marketing = the
information gap). Both lock shapes built and refused live this run —
whole-archive and chapters-only ZipCrypto — validator + epub-to-pdf errors
quoted, JSZip "Encrypted zip are not supported" quoted, byte-38 ciphertext
od-verified; w3c epub33 OCF passages + readium LCP passphrase passage
fetched and cited. Backups recorded: "epub highlights lost after replacing
a book" (recurrence seen this run — Kobo re-import-as-new-book threads,
Kindle Jan 2026 sideload-edit thread; mechanism is device-side annotation
stores, egress-gated on kobo/amazon help pages and untestable without a
device — partial in-repo proof only: an EPUB carries no annotations;
re-verify before writing); "ebook cover size" (store-dimension claims
still egress-gated — amazon/B&N re-verified blocked this run; kobolabs
passage fetchable — partial proof only, re-recorded).

Mode B record (2026-12-02): "epub to audiobook" written →
/blog/epub-to-audiobook (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified — 36
(icloud for kindle) egress-gated again: amazon.com + support.apple.com
CONNECT 000 via curl; landing lane checked first per dispatch (Dec 2 pace
1, count 0) but no concrete Dec landing row — next-locale decision still
needs es GSC data, djvu a pdf still tool-gated (no djvu slug in tools.js),
es rows engineering-lane/route-gated). Yesterday's two backups both still
gated and re-recorded: "epub highlights lost after replacing a book"
(kobo/amazon help egress-blocked, no device — help.kobo.com 000 this run);
"ebook cover size" (amazon/B&N store-dimension claims still unfetchable).
Fresh mine: scope:audiobook cluster ~1,040/mo unowned; recurrence =
r/selfhosted tool thread (2023, 213 upvotes) + MobileRead thread surfaced
in search (host blocked, named not linked) + live GitHub/PyPI ecosystem;
SERP all TTS-vendor marketing — mechanism post is the gap. Ownership split
recorded vs tool-backlog's future Listen mode (this URL = informational
produce-a-file routes; listen-now phrasings stay with /epub-reader if that
mode ever ships). Backups recorded this pass: kindle-locations cluster
("what does loc in kindle mean" 1,300 + variants ≈6k/mo, kd 16–25) —
dedup-FAILED: /blog/why-page-numbers-dont-exist-in-epub owns the mechanism
(dedicated h2, 128-byte chunking, verbatim "What is a Kindle location,
exactly?" FAQ) — enrichment of that URL only, never a new post; "ebook
file types / ebook file formats" (~1,100/mo combined) — overlap-risk vs
epub-vs-pdf-vs-mobi + kindle-file-format + /epub-format-guide pillar,
information-gain case unproven, check hard before ever writing. Rejected
on policy this pass: "epub .pub" 480/mo (navigational for a piracy site)
and "the editor is the authors extra epub" 320/mo (web-novel download
query) — never target.

Mode B record (2026-12-03): "epub unique identifier" written →
/blog/epub-unique-identifier (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified — 36
icloud-for-kindle egress-gated again: www.amazon.com + support.apple.com +
www.barnesandnoble.com CONNECT 000 via curl; landing lane checked first per
dispatch (Dec 3, landing pace 1, count 0) but no concrete Dec landing row —
next-locale needs es GSC data, djvu a pdf still tool-gated (no djvu slug in
tools.js), es rows engineering-lane/route-gated). Standing backups both
still gated and re-recorded: "epub highlights lost after replacing a book"
(help.kobo.com 000 re-verified this run, no device); "ebook cover size"
(amazon/B&N store-dimension claims still unfetchable). First fresh pick
"epub is one big file / no chapters" (decade of MobileRead one-html-file +
Calibre detect-chapters threads surfaced this run) dedup-FAILED pre-write:
/blog/epub-page-breaks owns the single-file mechanism, the
onefile/splitbook demo, the Kobo 10 MB claim, the splitter's one-part
honest edge and the "can I split one big content file" FAQ — enrichment of
that URL only, never a new post. Second pick taken: identifier/identity
family (absent from keywords.csv feeds, unowned in map, dedup per adopted
process BEFORE artifacts). Recurrence: MobileRead same-identifier
bookmark/replacement + 2014 identical-dc:identifier overwrite threads;
2020 Calibre→Kobo overwrite threads honestly attributed to
filename-template collisions, not identifiers — distinction kept in the
post. Proven this run: one manuscript converted twice live = two
urn:uuids two seconds apart; a deliberately different book carrying
specimen.epub's exact identifier passes the live validator (screenshot) —
single-file-check honesty; editor-never-touches-identifier and
dtb:uid-same-variable both code-verified. w3c epub33 identifier passages
fetched and quoted. No new backups this pass — the one-big-file and
drop-caps candidates are both now firmly dedup-dead, stop re-recording.

Mode B record (2026-12-04): "epub image formats" written →
/blog/epub-image-formats (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified — 36
icloud-for-kindle egress-gated again: www.amazon.com + support.apple.com +
www.barnesandnoble.com + help.kobo.com all CONNECT 000 via curl; landing
lane checked first per dispatch (Dec 4, landing pace 1, count 0) but no
concrete Dec landing row — next-locale needs es GSC data, djvu a pdf still
tool-gated (no djvu slug in tools.js), es rows engineering-lane/route-gated
(src/pages/es/ holds only [slug].astro, re-verified)). Standing backups
both still gated and re-recorded: "epub highlights lost after replacing a
book" (help.kobo.com 000 re-verified, no device); "ebook cover size"
(amazon/B&N store-dimension claims still unfetchable). This pick: the
jpg-or-png / does-epub-support-webp family — absent from keywords.csv
feeds, unowned in map; scope split vs epub-images-blurry (quality),
epub-images-not-showing (symptom) and reduce-epub-file-size (workflow)
recorded in the map row. Five-format gallery.epub built and driven through
four live tools this run; epub-to-pdf's silent WebP/SVG drop and the
compressor's JPEG-bytes-under-.png-name finding both disclosed in the post
(ENGINEERING NOTE in the map row). Backups recorded this pass: "epub media
overlays / read-along" (recurrence weak — one 2017 Adobe thread + a dead
plugin; no tool fit, our pipeline produces no audio — only write with a
genuinely distinct angle); "ebook back-of-book index" (recurrence NOT yet
established — seen only in passing while mining; verify on MobileRead +
InDesign community before ever writing).

Mode B record (2026-12-05): "superscript in epub" written →
/blog/superscript-in-epub (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified — 36
icloud-for-kindle egress-gated again: www.amazon.com + support.apple.com +
www.barnesandnoble.com CONNECT 000 via curl; landing lane checked first per
dispatch (Dec 5, landing pace 2, count 0) but no concrete Dec landing row —
next-locale needs es GSC data, djvu a pdf still tool-gated (no djvu slug in
tools.js, re-verified), es rows engineering-lane/route-gated (src/pages/es/
holds only [slug].astro, re-verified)). Standing backups both still gated
and re-recorded: "epub highlights lost after replacing a book"
(help.kobo.com 000 re-verified, no device); "ebook cover size" (amazon/B&N
store-dimension claims still unfetchable). This pick: superscript/subscript
formatting-loss family, unowned (scope split vs epub-footnotes /
math-in-epub / epub-italics-lost recorded in the map row); recurrence
WebSearch-verified across Adobe InDesign community, MobileRead ×4, Calibre
Launchpad 758667, Literature & Latte, CreativePro. Dual-encoding fixture
proven through four live tools; line-box harness measured in Chromium 158
(env version verified before citing; Georgia absent — claim written as
serif). Backup recorded this pass: "ebook cover stretched/distorted"
(recurrence seen this run — MobileRead threads incl. the Calibre 0.6.54
aspect-ratio default change and SVG-wrapper dimension mismatches, Adobe
InDesign image-distortion threads; cover cluster is crowded — needs a
scope split vs cover-not-showing / cover-shows-twice / add-cover AND
overlaps the egress-gated ebook-cover-size row — resolve both before it
can be a URL).

Mode B record (2026-12-07): "epub widows and orphans" written →
/blog/epub-widows-and-orphans (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified — 36
icloud-for-kindle egress-gated again: www.amazon.com + support.apple.com +
www.barnesandnoble.com + help.kobo.com all CONNECT 000 via curl; landing
lane checked first per dispatch (Dec 7, landing pace 2, count 0) but no
concrete Dec landing row — next-locale needs es GSC data, djvu a pdf still
tool-gated (no djvu slug in tools.js, re-verified), es rows
engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). Standing backups both still gated and re-recorded: "epub
highlights lost after replacing a book" (help.kobo.com 000 re-verified, no
device); "ebook cover size" (amazon/B&N store-dimension claims still
unfetchable). This pick: the widow/orphan stop-short-page family — absent
from keyword-research feeds, unowned in map (all corpus widow/orphan hits
were the 'orphaned stylesheet' phrasing); scope split vs epub-page-breaks
(chapter/file breaks) and epub-blank-pages (fully empty pages) recorded in
the map row. Recurrence: Adobe InDesign community keep-options-don't-export
thread + MobileRead Kobo threads 2013–2024. Three-policy fixture measured
in the paged harness, widows:4 book split 2+2 by live /epub-to-pdf against
its own declared policy, Style Studio relink removing the locks verified
end-to-end. Backup recorded this pass: "audio and video in epub" (embedded
media not playing — recurrence verified this run: Adobe community ×4 incl.
video-audio-does-not-play-on-epub-file-export + MobileRead
Kobo-no-embedded-media thread; scope split vs epub-to-audiobook (TTS
produce-a-file) and the weak media-overlays note of 12-04 required before
writing; ffmpeg-built fixtures + live tool runs would be the in-repo proof
— device playback claims stay egress-gated).

Mode B record (2026-12-08): "audio and video in epub" written →
/blog/audio-and-video-in-epub (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified — 36
icloud-for-kindle egress-gated again: www.amazon.com + support.apple.com +
www.barnesandnoble.com + help.kobo.com all CONNECT 000 via curl; landing
lane checked first per dispatch (Dec 8, landing pace 2, count 0) but no
concrete Dec landing row — next-locale needs es GSC data, djvu a pdf still
tool-gated (no djvu slug in tools.js, re-verified), es rows
engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). The 12-07 backup taken with both pre-conditions resolved:
scope split recorded (epub-to-audiobook owns TTS produce-a-file, Media
Overlays named as separate machinery in one paragraph per the 12-04
weak-recurrence note, this URL owns playback media embedded in chapters);
recurrence re-verified this run on Adobe InDesign community (×4 threads)
and MobileRead. ffmpeg-built MP3+H.264 fixtures in a hand-built
mediabook.epub; Chromium 158 playback probes; live epub-to-pdf flattening
run; live html-to-epub iframe-strip + starving-player run; live validator
passing both books — all first-hand, 4 screenshots; w3c epub33 +
kobolabs/epub-spec passages fetched and quoted. Standing backups still
gated and re-recorded: "epub highlights lost after replacing a book"
(help.kobo.com 000 re-verified, no device); "ebook cover size" (amazon/B&N
store-dimension claims still unfetchable). New backup recorded this pass:
"epub table of contents not clickable / nav vs NCX confusion" — seen while
mining the Adobe threads, but dedup-risky vs
/blog/epub-table-of-contents-problems (symptom table) and
/blog/epub-nested-table-of-contents — scope check hard before ever
writing.

Mode B record (2026-12-09): "extract images from epub" written →
/blog/extract-images-from-epub (full gate/evidence record in
keyword-map.csv; every assigned Dec row 36–39 shipped or gated this run,
re-verified — 37/38/39 shipped; 36 icloud-for-kindle egress-gated again:
www.amazon.com + support.apple.com + www.barnesandnoble.com + help.kobo.com
all CONNECT 000 via curl this run; landing lane checked first per dispatch
(Dec 9, landing pace 3, count 0) but no concrete Dec landing row —
next-locale needs es GSC data, djvu a pdf still tool-gated (no djvu slug in
tools.js, re-verified), es rows engineering-lane/route-gated (src/pages/es/
holds only [slug].astro, re-verified)). Fresh mine: extraction family
absent from keywords.csv feeds (transactional pair:epub-to-image stays
monitor lane); recurrence verified via MobileRead cover-extraction threads,
the ExifTool forum and the single-purpose tool ecosystem (epub-extract-jpeg,
epub2zip, ebooklib gists, File Juicer, uncover). Scope split recorded:
convert-epub-to-html owns markup/text reuse, epub-downloaded-as-zip owns
the label triage, epub-image-formats owns format support — this URL owns
getting the pictures out, byte-identical. ffmpeg-built plates → live
/cbz-to-epub book → rename/unzip/cmp byte-identity demo → live
/epub-to-docx images-dropped counter-demo, all first-hand, 2 screenshots;
w3c epub33 unzip passage + epub2zip README fetched and quoted. Standing
backups still gated and re-recorded: "epub highlights lost after replacing
a book" (help.kobo.com 000 re-verified, no device); "ebook cover size"
(amazon/B&N store-dimension claims still unfetchable). The 12-08
"toc not clickable / nav vs NCX" backup remains dedup-risky vs
/blog/epub-table-of-contents-problems + /blog/epub-nested-table-of-contents
— scope check hard before ever writing.

Mode B record (2026-12-10): "ebook index" written → /blog/ebook-index (full
gate/evidence record in keyword-map.csv; every assigned Dec row 36–39 shipped
or gated this run, re-verified — 37/38/39 shipped; 36 icloud-for-kindle
egress-gated again: www.amazon.com + support.apple.com +
www.barnesandnoble.com + help.kobo.com all CONNECT 403 this run; landing
lane checked first per dispatch (Dec 10, landing pace 3, count 0) but no
concrete Dec landing row — next-locale needs es GSC data, djvu a pdf still
tool-gated (no djvu slug in tools.js, re-verified), es rows
engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). Fresh mine: back-of-book index family absent from
keywords.csv feeds (the "index of epub books" rows are download-directory
intent — left alone); recurrence WebSearch-verified on MobileRead (print
index useless once reflowable, link-by-link manual indexes, pageList
ignored by readers) + Adobe InDesign community (index links survive PDF
export, die in EPUB) + ALLi/Reedsy/Kindlepreneur guides. First-pick "drop
caps" dedup-FAILED pre-write this run: owned by /blog/ebook-chapter-openings
(map notes name drop caps / first-line indents) — enrichment only, never a
new URL. Scope splits recorded: why-page-numbers keeps the no-pages
mechanism + kindle locations, epub-links-not-working keeps broken-link
repair, this URL owns the index apparatus. Honest own-tool finding shipped:
/html-to-epub splits at h1 but leaves bare-fragment hrefs unrewritten, so a
single-file manuscript's index links all die (engineering note: rewriting
fragment hrefs to follow their id across the split would fix it). Backups
recorded: "ebook front matter order" (what goes where in an ebook, spine +
landmarks angle — recurrence NOT yet verified, check r/selfpublish +
MobileRead before writing; dedup-check vs epub-opens-at-wrong-page's
start-position scope first); standing gated: "epub highlights lost after
replacing a book" (help.kobo.com still CONNECT 403 this run, no device);
"ebook cover size" (amazon/B&N store-dimension claims still unfetchable).

Mode B record (2026-12-13): "ebook front matter" written →
/blog/ebook-front-matter (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified —
37/38/39 shipped; 36 icloud-for-kindle egress-gated again: www.amazon.com +
support.apple.com + help.kobo.com + www.barnesandnoble.com all CONNECT 403
this run; landing lane checked first per dispatch (Dec 13, landing pace 3,
count 0) but no concrete Dec landing row — next-locale needs es GSC data,
djvu a pdf still tool-gated (no djvu slug in tools.js, re-verified), es rows
engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). The 12-10 "ebook front matter order" backup taken with both
pre-conditions resolved: recurrence verified this run (MobileRead ordering +
title-page-redundancy threads; Standard Ebooks structure chapter — its
source repo fetchable via raw.githubusercontent while standardebooks.org
itself is egress-blocked; KDP/Pressbooks surfaced but blocked, so no
KDP/Chicago claims made) and the dedup risk resolved by scope:
epub-opens-at-wrong-page keeps the start-position pin, what-is-inside-an-epub
keeps package anatomy, this URL owns which sections / what order / what
ebooks drop. frontbook.epub + manuscript.docx hand-built fixtures, three
live tool runs (validator pass, docx-to-epub front-matter-swept-into-
chapter-001 demo, merge mid-book front-matter demo), three screenshots;
spine + SSV passages and the SE manual quoted verbatim from fetched sources.
Standing backups still gated and re-recorded: "epub highlights lost after
replacing a book" (help.kobo.com CONNECT 403 re-verified this run, no
device); "ebook cover size" (amazon/B&N store-dimension claims still
unfetchable). The 12-08 "toc not clickable / nav vs NCX" backup remains
dedup-risky vs /blog/epub-table-of-contents-problems +
/blog/epub-nested-table-of-contents — scope check hard before ever writing.
New caution recorded this pass: "ebook back matter order" is the sibling
intent — likely enrichment of /blog/ebook-front-matter (its table and
SE-manual framing already cover the partition), not a new URL.

Mode B record (2026-12-14): "epub accessibility" written →
/blog/epub-accessibility (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified —
37/38/39 shipped; 36 icloud-for-kindle egress-gated again: www.amazon.com +
support.apple.com ENOTFOUND via WebFetch this run; landing lane checked
first per dispatch (Dec 14, landing pace 4, count 0) but no concrete Dec
landing row — next-locale needs es GSC data, djvu a pdf still tool-gated
(no djvu slug in tools.js, re-verified), es rows engineering-lane/
route-gated (src/pages/es/ holds only [slug].astro, re-verified)). Fresh
mine: EAA-era accessibility-metadata confusion (ALLi article series +
accessibility-act tag, KGL EAA FAQ, W3C publishing-CG threads); the
accessibility family's head was unowned and the corpus had nothing on the
five schema.org discoverability properties. w3.org is egress-blocked but
both the a11y 1.1 spec and the EAA mapping note were fetched from their
w3c/epub-specs sources via raw.githubusercontent and quoted verbatim.
Honest own-tool findings shipped: write.js emits no accessibility
metadata in any converted book (OPF quoted), validateEpub never reads
schema:access* (said so in the post), /epub-metadata-editor preserves a
hand-added block byte-identically (diff-verified, screenshot). Standing
backups still gated and re-recorded: "epub highlights lost after
replacing a book" (help.kobo.com unverifiable, no device); "ebook cover
size" (amazon/B&N store-dimension claims still unfetchable). The
"toc not clickable / nav vs NCX" backup remains dedup-risky vs
/blog/epub-table-of-contents-problems + /blog/epub-nested-table-of-
contents. New backup recorded this pass: "epub image captions" (figure/
figcaption survival through conversion — recurrence NOT yet verified,
check InDesign community + MobileRead before writing; dedup looks clear:
no image post owns the caption layer).

Mode B record (2026-12-15): "epub image captions" written →
/blog/epub-image-captions (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified —
37/38/39 shipped; 36 icloud-for-kindle egress-gated again: www.amazon.com +
support.apple.com + www.barnesandnoble.com + help.kobo.com all CONNECT 403
via proxy this run; landing lane checked first per dispatch (Dec 15, landing
pace 4, count 0) but no concrete Dec landing row — next-locale needs es GSC
data, djvu a pdf still tool-gated (no djvu slug in tools.js, re-verified),
es rows engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). The 2026-12-14 image-captions backup taken with recurrence
verified this run (Adobe InDesign community ×5 caption threads, CreativePro
keep-captions threads, MobileRead May 2024) and dedup clear — no post owns
the caption layer; scope split vs epub-alt-text (description layer) and the
four image posts recorded in the map row. All first-hand: Word Caption style
→ plain p through live /docx-to-epub (image byte-identical, pairing never
forms); 480×620 plate stranding its caption at a 320×480 page boundary in
Chromium 158 (img bottom 469.3/480, caption 35.7 px to next page) vs
break-inside:avoid moving the figure whole; live /html-to-epub keeping
figure/figcaption but stripping class styling and packing no image; live
/epub-to-docx dropping the image while the caption survives as anonymous
prose; +40 B hand repair validating live. Three engineering notes in the map
row (STYLESHEET has no keep/figcaption rule; epubToDocx image branch's
promised note never ships; no Caption style mapping). Standing backups still
gated and re-recorded: "epub highlights lost after replacing a book"
(help.kobo.com CONNECT 403 re-verified this run, no device); "ebook cover
size" (amazon/B&N store-dimension claims still unfetchable). The
"toc not clickable / nav vs NCX" backup remains dedup-risky vs
/blog/epub-table-of-contents-problems + /blog/epub-nested-table-of-contents
— scope check hard before ever writing.

Mode B record (2026-12-16): "ebook cover stretched" written →
/blog/ebook-cover-stretched (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified —
37/38/39 shipped; 36 icloud-for-kindle egress-gated again: www.amazon.com +
support.apple.com + www.barnesandnoble.com + help.kobo.com + kdp.amazon.com
all CONNECT 403 via proxy this run; landing lane checked first per dispatch
(Dec 16, landing pace 4, count 0) but no concrete Dec landing row —
next-locale needs es GSC data, djvu a pdf still tool-gated (no djvu slug in
tools.js, re-verified), es rows engineering-lane/route-gated (src/pages/es/
holds only [slug].astro, re-verified)). The 2026-12-05 cover-stretched
backup taken with both pre-conditions resolved: scope split recorded (the
four cover/image posts keep absence / workflow / duplication / quality, the
egress-gated cover-size row keeps store pixel claims — none made; this URL
owns render-time geometry) and recurrence re-verified (MobileRead 2010–2023
preserve-cover-aspect-ratio threads). Calibre CoverManager + SVG spec coords
source fetched via raw.githubusercontent, quoted verbatim. All first-hand:
stretchbook/meetbook pair measured in Chromium (0.75 / 1.333 vs 1.0), live
cover-editor swap leaving the 831 B titlepage byte-identical, live validator
passes, live epub-to-pdf drops the SVG-wrapped cover (2 pages, 0 images —
engineering note in the map row). Standing backups re-recorded: "epub
highlights lost after replacing a book" (help.kobo.com CONNECT 403
re-verified, no device); "epub blockquote lost after conversion" (fresh
candidate, recurrence seen this run — Literature & Latte ×3 + InDesign +
Calibre launchpad — but dedup-risky vs epub-paragraph-indents +
epub-italics-lost; needs a clean scope split before writing). The
"ebook cover size" backup graduates to partially-consumed: this post now
carries the no-store-claims shape guidance; only the store-dimension intent
remains, still egress-gated.

Mode B record (2026-12-17): "epub block quotes" written →
/blog/epub-block-quotes (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified —
37/38/39 shipped; 36 icloud-for-kindle egress-gated again: www.amazon.com +
support.apple.com + www.barnesandnoble.com + help.kobo.com all CONNECT 403
via proxy this run; landing lane checked first per dispatch (Dec 17, landing
pace 4, count 0) but no concrete Dec landing row — next-locale needs es GSC
data, djvu a pdf still tool-gated (no djvu slug in tools.js, re-verified),
es rows engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). The 2026-12-16 blockquote backup taken with both
pre-conditions resolved: recurrence re-verified this run (Literature &
Latte compile threads across a decade, MobileRead calibre blockquote
threads, Calibre Launchpad 1987011, Adobe InDesign community) and the
dedup risk resolved by scope: epub-paragraph-indents keeps first-line
indents + whitespace collapse, epub-italics-lost keeps inline emphasis,
epub-smart-quotes keeps quote characters — this URL owns the block-level
quotation and its three indent channels (characters / formatting /
structure). Core proof all live: markdown > survives as real blockquote
(multi-paragraph intact), Word Quote style + ruler indent both flatten to
bare p (mammoth default map has no Quote mapping, code-verified), html
blockquote survives while classed div + inline style are stripped;
round-trip finding — epub-to-docx re-insets as direct formatting, adds
italics the manuscript never had, fuses multi-paragraph quotes
(htmlToBlocks textContent), and the second hop deletes the quote entirely.
Standing backups re-recorded: "epub highlights lost after replacing a
book" (help.kobo.com CONNECT 403 re-verified this run, no device);
"toc not clickable / nav vs NCX" (still dedup-risky vs
/blog/epub-table-of-contents-problems +
/blog/epub-nested-table-of-contents — scope check hard before ever
writing).

Mode B record (2026-12-18): "epub multiple authors" written →
/blog/epub-multiple-authors (full gate/evidence record in keyword-map.csv;
every assigned Dec row 36–39 shipped or gated this run, re-verified —
37/38/39 shipped; 36 icloud-for-kindle egress-gated again: www.amazon.com +
support.apple.com + www.barnesandnoble.com + help.kobo.com all CONNECT 403
via proxy this run; landing lane checked first per dispatch (Dec 18, landing
pace 5, count 0) but no concrete Dec landing row — next-locale needs es GSC
data, djvu a pdf still tool-gated (no djvu slug in tools.js, re-verified),
es rows engineering-lane/route-gated (src/pages/es/ holds only [slug].astro,
re-verified)). Fresh mine: multi-author/contributor-credit family absent
from keywords.csv feeds; recurrence WebSearch-verified (MobileRead
multiple-dc:creator, Kobo first-author-only, translator-shown-as-author
threads; idpf.org multiple-authors thread — hosts blocked, named not
linked). Scope split recorded: epub-author-sort keeps filing/file-as,
epub-shows-wrong-title keeps the display-name symptom, epub-series-metadata
keeps grouping — this URL owns the credit layer (repeating dc:creator,
document-order priority, dc:contributor + marc:relators trl/edt). Own-tool
proof all live: hand-built duet.epub (two creators + translator refinement)
passes the validator; editor prefill shows first creator only (read.js
first-match, code-verified); editor edit rewrites creator01 only, leaves
creator02 + contributor byte-untouched (setDcValue non-global regex);
write.js born-single-creator with no contributor path. ENGINEERING NOTES in
the map row: editMetadata never bumps dcterms:modified; no form field can
add a second person. Standing backups re-recorded: "epub highlights lost
after replacing a book" (help.kobo.com CONNECT 403 re-verified, no device);
"toc not clickable / nav vs NCX" (still dedup-risky vs
/blog/epub-table-of-contents-problems +
/blog/epub-nested-table-of-contents — scope check hard before ever
writing).

## Owned — refresh only (do not write new posts)

| Question | Owned by | Action if revisited |
|---|---|---|
| EPUB shows on the shelf but won't open on tap | /blog/fixing-corrupt-epub-files | Expand that post (e.g. per-app symptoms section) |
| How do I read EPUB on my Kindle now? | /blog/send-epub-to-kindle | Expand (device table, troubleshooting section) |
| Image-heavy EPUB is 300 MB and gets rejected | /blog/reduce-epub-file-size | Expand (KDP delivery-fee maths is already in) |
| Which format should my book be in? | /blog/epub-vs-pdf-vs-mobi | Pillar — keep current |
| How do I save a Word document as EPUB? (320/mo, top of topic:question feed 2026-08-15) | /blog/convert-word-to-epub | Expand/refresh that post — strongest un-gated refresh candidate from the Aug 15 mining pass |

## Removed from the inherited seed list

These rows referenced tools this site does not have (EPUB Editor, Repair Tool,
Font Embedder, TOC Generator, Previewer, "EPUB to Kindle" converter). Each was
either remapped to a real page above or parked as informational. The stale
"WRITTEN (Jul 2026)" status on the PDF-formatting row was false and was reset
to queued.
