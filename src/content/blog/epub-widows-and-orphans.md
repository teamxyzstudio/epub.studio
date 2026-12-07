---
title: 'EPUB widows and orphans: why pages stop short'
excerpt: 'EPUB widows and orphans decide where pages may break. We measured the hidden default, a widows:4 lock and a widows:1 override in a paged viewer.'
category: 'Typesetting'
ogImage: '/blog-og/epub-widows-and-orphans.png'
date: 2026-12-07
author:
  name: 'Mofid Ansari'
  initial: 'M'
tools:
  - style-studio
  - epub-to-pdf
  - epub-validator
faqs:
  - q: 'What are widows and orphans in an ebook?'
    a: 'An orphan is a paragraph''s first line left alone at the bottom of a page; a widow is its last line standing alone at the top of the next. Both terms come from print, and reading apps police them with two CSS properties of the same names, which set the minimum number of lines a paragraph may leave on either side of a page break.'
  - q: 'Why does my ereader leave a gap at the bottom of the page?'
    a: 'Usually because a paragraph was about to break in a way the widows or orphans rule forbids, so the engine moved one or more lines — sometimes the whole paragraph — to the next page. The space those lines vacated stays empty. The gap is the rule working, not the file failing, which is why the book looks fine on a different screen size.'
  - q: 'What values should I set for widows and orphans in EPUB CSS?'
    a: 'Setting both to 1 allows any split, which fills every page and permits lonely lines. Leaving them unset means the engine default, which is 2 in the CSS specification. Values above 2 buy cleaner paragraph breaks at the price of larger gaps, and a paragraph with fewer lines than the value must stay on one page entirely, which is how a four-line setting ends up moving whole paragraphs.'
  - q: 'Does the EPUB validator check widows and orphans?'
    a: 'No. Validation is about structure — the container, the manifest, the navigation — not typography. Our validator passed the test book that carried a widows:4 lock and the one with no rule at all with the same report. No widow or orphan setting, however extreme, makes an EPUB invalid.'
  - q: 'Why does the same book show gaps in one app and not another?'
    a: 'Page geometry decides where paragraph boundaries fall, and every app builds different pages from its own screen size, margins and type settings. A break that violates the widows rule on one page size is perfectly legal on another, so the same paragraph triggers a move in one app and sits flush in the next. Engines may also ship different default values or override the book''s.'
  - q: 'Can I stop my reading app from moving lines to the next page?'
    a: 'Almost no reading app exposes a widows and orphans switch, so you cannot usually turn the behaviour off in a menu. What you can change is the input: restyling the book replaces whatever values its stylesheets declare, and any change to font size or margins reflows the pages so the collisions land somewhere else.'
draft: false
---

A page that ends two lines early, for no visible reason. A chapter where
every screen is full except one, and the one stops short as if the book
drew breath. This comes up on MobileRead year after year, and on Adobe's
InDesign forum from authors whose carefully set keep options vanished the
moment they exported to EPUB. The culprit is almost always **widows and
orphans** — two of the oldest rules in typesetting, enforced silently by
every paginating reading engine, with a default the book never has to
declare.

<div class="callout">
<div class="callout-kicker">The short answer</div>
The gap at the bottom of the page is text that was <strong>moved</strong>. A paragraph may not leave its first line stranded before a page break (an orphan) or push its last line alone past one (a widow), so the engine relocates lines — sometimes whole paragraphs — and the space they vacated stays empty. The book, the app and the device are all behaving correctly.
</div>

## Widows and orphans: two print rules, still enforced

The names are centuries old. An *orphan* is a paragraph's opening line
left alone at the foot of a page; a *widow* is its closing line standing
alone at the top of the next. Hand compositors fixed both by eye. CSS
fixes them with two properties that carry the same names: `orphans` is
the minimum number of lines a paragraph must keep *before* a break,
`widows` the minimum it must carry *after* one.

Two details in the
[CSS fragmentation specification](https://github.com/w3c/csswg-drafts/blob/main/css-break-3/Overview.bs)
explain nearly everything readers observe. First, the initial value of
both properties is **2** — not 0, not "off". A book that says nothing
about widows gets widow control anyway. Second, a paragraph with fewer
lines than the value "must be kept together" in its entirety. Crank
`orphans` to 4 and every three-line paragraph near a page bottom stops
being splittable at all — it jumps to the next page whole, and the gap it
leaves is its full height.

## The engine votes even when the book abstains

It is not only the specification's default. Readium CSS — the stylesheet
layer that Readium-based reading apps inject around your book — declares
the policy explicitly:
[`body { widows: 2; orphans: 2 }`](https://github.com/readium/readium-css/blob/master/css/dist/ReadiumCSS-before.css),
relaxed to 1 for table cells and figure captions, where a lonely line
bothers nobody.

Our own converters sit at the other end of the same spectrum. The
stylesheet that `/txt-to-epub`, `/docx-to-epub` and the rest write into
every book sets `page-break-after: avoid` on headings — a heading should
not be the last thing on a page — and says nothing at all about widows
or orphans. That is deliberate, and it means every book these tools
produce leans on the engine's own default. So does Style Studio's
generated stylesheet. If you have never once thought about widows, your
book has had widow control set to 2 this whole time, by someone else.

## Same text, three policies, measured

Claims about invisible defaults deserve measurements. We hand-built
widowbook.epub (5,512 bytes) this session: three chapters carrying the
identical six paragraphs, each linking a different 89–108 byte
stylesheet — `control.css` declares nothing, `relaxed.css` sets
`widows: 1; orphans: 1`, `locked.css` sets `widows: 4; orphans: 4`. We
paginated all three in Chromium 158 with the same CSS fragmentation
machinery paginated reading apps build on: pages of 300 × 312 pixels,
13 lines of 24 pixels each, Georgia at 16 px, and layout probes reading
back where every line actually landed.

| Stylesheet | Page 1 | Page 2 | Page 3 |
|---|---|---|---|
| control.css — nothing declared | 13 lines, flush | 11 lines, 38 px empty | 11 lines, 38 px empty |
| relaxed.css — `widows:1; orphans:1` | 13 lines, flush | 13 lines, flush | 13 lines, flush |
| locked.css — `widows:4; orphans:4` | 9 lines, **103 px empty** | 13 lines, flush | 13 lines, flush |

The control chapter — the one that looks like every ordinary EPUB —
stops 38 pixels short on two consecutive pages: a four-line paragraph
could not legally leave a single line behind under the default of 2, so
it moved whole, one line plus its spacing at a time. The relaxed chapter
fills every page to the last slot. The locked chapter opens with a hole
103 pixels deep — four and a third lines of nothing — because a
seven-line paragraph near the bottom could not split anywhere that left
four lines on each side.

<figure>
<img src="/blog-media/epub-widows-and-orphans/paged-harness-three-policies.png" alt="Three two-page spreads of the same test chapter stacked vertically, labelled control.css — nothing declared, relaxed.css — widows:1; orphans:1, and locked.css — widows:4; orphans:4. The control spread's second page ends with visible blank space after 'stays empty.', the relaxed spread's second page runs one line longer and ends flush with 'That vacated space is the symptom people', and the locked spread's first page stops after its first paragraph, leaving a deep blank block before the next page picks up the text." width="1416" loading="lazy" />
<figcaption>widowbook.epub in the paged harness: identical text under three widow/orphan policies. The gaps are lines the rule refused to place.</figcaption>
</figure>

Notice what this means in reverse. Those 38-pixel shortfalls are the
*default* experience — the mild, mostly unnoticed cost every paginated
book pays for never showing a lonely line. People only start searching
when the arithmetic gets unlucky, or when a print-minded stylesheet
ships values like 4 and the cost stops being mild. Where chapters break
across files is a [different mechanism](/blog/epub-page-breaks), and a
page that is *entirely* empty is
[its own fault class](/blog/epub-blank-pages) — this rule only ever
shaves lines off the bottom.

## What a format conversion does to the keeps

Conversion is where author-side careful work quietly exits. Our
[EPUB to PDF converter](/epub-to-pdf) re-typesets the book line by
line: it measures each line, checks whether it still fits the current
page, and starts a new page when it does not. We read that loop in the
source before testing it — there is no look-back and no look-ahead, and
the converter never reads the book's CSS at all.

So we fed it a test book whose stylesheet demands `widows: 4;
orphans: 4`, with a four-line paragraph engineered to straddle the A4
page boundary. The live tool converted the 2,553-byte EPUB to a
5,201-byte PDF — and split that paragraph two lines and two lines
across pages 2 and 3. Under the book's own declared policy that split
is illegal twice over; a four-line paragraph with those settings may
not split at all. The exported PDF does it without hesitation, because
the pagination loop counts points, not lines of sibling context.

<figure>
<img src="/blog-media/epub-widows-and-orphans/epub-to-pdf-done.png" alt="The epub.studio EPUB to PDF tool's finished state: a pink check mark above 'Your PDF is ready', the line 'pdfbook.pdf · 5 KB · never left your device', and a Download PDF button." width="760" loading="lazy" />
<figcaption>The live /epub-to-pdf run on the widows:4 test book: pdfbook.pdf, 5 KB. Inside it, the watched paragraph splits 2 + 2 — a break its own stylesheet forbids.</figcaption>
</figure>

The honest conclusion cuts both ways: if you need print-grade keep
control, a reflowable-to-fixed conversion through any line-counting
pipeline is where you check the output, and if you only need the text,
none of this matters.

## Clearing a lock you didn't write

For a reader staring at gap-ridden pages, the practical fix is to stop
arguing with the book's stylesheet and replace it. We dropped
widowbook.epub into Style Studio — the page loads with its Classic
novel preset, EB Garamond at 19 px — and downloaded. The output,
widow-study.epub (5,512 → 6,237 bytes), relinks every chapter to one
generated `epub-studio.css` of 1,141 bytes that keeps the
heading-keep rule and declares no widows or orphans values at all; the
three original policy stylesheets stay in the archive, orphaned in the
other sense of the word — present, referenced by nothing.

Re-running the same paged harness on the restyled book: all three
chapters now paginate identically, 13 lines on every page, no gaps at
this geometry. The `widows: 4` lock and the `widows: 1` override are
both gone, and the book is back under one engine-wide policy. To be
precise about what that buys: the restyle removes the book's locks, it
does not grant immunity — the engine's own default still governs, as it
should.

<figure>
<img src="/blog-media/epub-widows-and-orphans/style-studio-widowbook.png" alt="Style Studio with widowbook.epub open, header reading 'widowbook.epub → widow-study.epub' and '3 chapters'. The preview shows the test chapter 'How pages end' set in EB Garamond with a drop cap, the Classic novel preset selected in the sidebar, and a Download ready button reading 'widow-study.epub · 5 KB'." width="1440" loading="lazy" />
<figcaption>Style Studio on the test book: the restyle replaces all three policy stylesheets with one generated sheet carrying no widow or orphan rules.</figcaption>
</figure>

One boundary worth naming: none of this is a validity question. The
live validator passes the locked book, the relaxed book and the
restyled book with the identical report, because widows and orphans are
taste, not structure.

<figure>
<img src="/blog-media/epub-widows-and-orphans/validator-widowbook.png" alt="The epub.studio validator's result card: a pink check mark above 'This EPUB is valid' and the line 'OK — No problems found. This EPUB is structurally valid.'" width="760" loading="lazy" />
<figcaption>The validator on widowbook.epub: "No problems found." A widows:4 lock is legal — just expensive.</figcaption>
</figure>

## Who should set what

Authors: leave the properties alone unless you have a reason, and if
you have a reason, know the price — every increment above 2 converts
awkward breaks into empty page-bottoms, and on small phone screens
those arrive constantly. Never ship print values into reflow out of
habit; the InDesign keep options that protect a fixed page have no
business governing a page that does not exist until a stranger's device
draws it. One honest limitation from our side: we could not test how
Kindle, Apple Books or Kobo devices weigh these properties — nothing
here claims device behaviour we have not seen.

Readers: the gap is not damage, and nothing needs repairing. But if a
particular book's bottoms look ragged enough to annoy, open it in
[Style Studio](/style-studio), pick any preset, and download — the
book's own locks go away with the rest of its stylesheet decisions, and
the pages are rebuilt by the engine's milder judgement.
