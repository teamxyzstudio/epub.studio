---
title: 'Superscript in EPUB: why raised text falls flat'
excerpt: 'Superscript in EPUB survives as a real sup element and flattens as a styled span. We ran both encodings through live tools and measured the difference.'
category: 'Typesetting'
ogImage: '/blog-og/superscript-in-epub.png'
date: 2026-12-05
author:
  name: 'Shahid Ansari'
  initial: 'S'
tools:
  - html-to-epub
  - docx-to-epub
  - epub-validator
faqs:
  - q: 'Why did my superscripts disappear when I converted my book to EPUB?'
    a: 'Almost always because they were encoded as styled text — a span with a character-style class carrying vertical-align and a smaller font size — rather than as real sup elements. Conversion pipelines strip class attributes and drop embedded stylesheets as part of cleaning the markup, and when the style goes, the character drops to the baseline at full size. Superscript encoded as a sup element survives the same trip untouched.'
  - q: 'Does EPUB support superscript and subscript?'
    a: 'Yes, completely. EPUB chapters are XHTML, and the sup and sub elements have been part of HTML from the start. Reading apps ship their own default styling for both — a smaller size and a shifted baseline — so a book needs no stylesheet rule at all for them to render raised or lowered.'
  - q: 'Can I fix a book where the superscripts have already flattened?'
    a: 'Yes, if you can edit the chapter markup. Find the characters that should be raised — they are still there, just at full size — and wrap them in sup or sub elements instead of the dead spans. That is a source-level edit in an EPUB editor such as Sigil or Calibre''s editor. If the original manuscript still exists, re-exporting with real formatting is usually faster than patching the output.'
  - q: 'Are Unicode superscript characters like the squared sign a good substitute?'
    a: 'They are the only form that survives conversion to plain text, because they are characters rather than markup. But the set is patchy — digits exist as superscripts, while subscript letters are mostly missing — not every font carries them, and they are different characters to search engines and find-in-book, so a search for m2 will not match the squared sign. Use them for isolated symbols, not as a general replacement.'
  - q: 'Why are lines with footnote markers spaced further apart than the rest?'
    a: 'Default superscript styling raises the character''s line box, and the line grows to contain it. In our measurement the gap between baselines went from 27 px to 30 px on every line that carried a marker. A one-line stylesheet rule — line-height: 0 on sup and sub — lets the raised character overlap the leading instead of pushing it, and the spacing evens out again.'
draft: false
---

This question keeps surfacing on Adobe's InDesign community, on MobileRead
and in Calibre's bug tracker: a book leaves the writing tool with tidy
superscript footnote numbers and chemical formulas, and arrives in the
reading app with every one of them sitting flat on the baseline at full
size. The notes still work. The characters are all there. They have just
stopped being raised.

Superscript in EPUB fails for a reason that has nothing to do with the
reading app being fussy. "Superscript" can be spelled two different ways
inside a file, and conversion treats them very differently. One spelling is
structure. The other is decoration — and decoration is what conversion
pipelines strip first.

<div class="callout">
<div class="callout-kicker">The short answer</div>
Superscript encoded as a real <strong>&lt;sup&gt;</strong> element survives
conversion. Superscript encoded as a styled span — a class carrying
<strong>vertical-align: super</strong> and a smaller font size — is one
stylesheet-strip away from flattening into an ordinary character. If your
raised text fell flat, the file almost certainly used the second spelling.
</div>

## Two spellings of raised text, one of them fragile

HTML has carried `<sup>` and `<sub>` since the beginning, and EPUB chapters
are XHTML, so every EPUB reader understands them. [MDN's reference](https://github.com/mdn/content/blob/main/files/en-us/web/html/reference/elements/sup/index.md)
defines `sup` as "inline text which is to be displayed as superscript for
solely typographical reasons" — exponents, ordinals, superior lettering —
and [the sub element](https://github.com/mdn/content/blob/main/files/en-us/web/html/reference/elements/sub/index.md)
as its mirror for chemical formulas and variable subscripts. The practical
consequence matters more than the definition: reading apps ship their own
default styling for these two elements. Smaller size, shifted baseline, no
stylesheet required. The meaning travels inside the tag itself.

The second spelling comes out of page-layout tools and word processors that
think in character styles rather than semantics:

```html
<style>
  .super { vertical-align: super; font-size: 0.75em; }
</style>
<p>E = mc<span class="super">2</span></p>
```

That renders identically — until something between the manuscript and the
reader discards the stylesheet or the class attribute. Converters do exactly
that, routinely, because sanitising arbitrary HTML into the strict XHTML
subset EPUB requires means dropping attributes and embedded style blocks
that could break downstream. The span stays; its meaning was in the CSS,
and the CSS is gone.

Word's own file format is a third spelling: superscript in a .docx is a run
property called `w:vertAlign`, which the exporter has to translate into one
of the other two. Which one it picks decides the book's fate.

## One file, both spellings, through a live converter

We built a 680-byte test page carrying the same sentence twice — once with
real elements, once with styled spans — and dropped it on our HTML to EPUB
converter. It produced a 2,716-byte EPUB, and
the chapter inside tells the whole story:

```html
<p>Marked with real elements: energy is E = mc<sup>2</sup>, water is
H<sub>2</sub>O, the area was 12 m<sup>2</sup> …</p>
<p>Marked with styled spans: energy is E = mc<span>2</span>, water is
H<span>2</span>O, the area was 12 m<span>2</span> …</p>
```

The `<sup>` and `<sub>` elements came through verbatim. The spans survived
as elements but arrived bare — our converter strips `class` and `style`
attributes and removes `<style>` blocks during sanitisation, which is the
same housekeeping most pipelines perform. A bare `<span>2</span>` renders
as an ordinary 2, on the baseline, at full size. Both paragraphs are valid.
One of them lies flat.

<figure>
<img src="/blog-media/superscript-in-epub/html-to-epub-done.png" alt="The HTML to EPUB converter's done panel: 'Your EPUB is ready — science-notes.epub · 3 KB · never left your device', above a 'Style it before downloading' button and a 'Download without styling' option." width="720" loading="lazy" />
<figcaption>science-notes.html → science-notes.epub through the live converter: 680 bytes in, 2,716 bytes out, both encodings on board.</figcaption>
</figure>

The Word road, in our pipeline at least, is safe. We hand-built a 2,058-byte
.docx whose runs carry real `w:vertAlign` properties — the thing Word's
superscript button writes — and ran it through the
[Word to EPUB converter](/docx-to-epub). The output chapter:

```html
<p>Energy is E = mc<sup>2</sup>, water is H<sub>2</sub>O, and the
sample measured 12 m<sup>2</sup> exactly.<sup>1</sup></p>
```

Real elements, every time. Worth noticing: the stylesheet our converter
generates contains no `sup` or `sub` rules at all. The raised rendering you
see in a reader is the app's own default styling for the element. That is
the point in one sentence — semantics travel on their own, decoration needs
an escort that rarely survives the trip.

## Plain text dissolves even the real thing

Run the same book the other way and the marks dissolve entirely. Our
EPUB to TXT converter reduced science-notes.epub to 288 bytes of plain
text, and both paragraphs now read identically:

```text
energy is E = mc2, water is H2O, the area was 12 m2,
and the claim carries a footnote marker.1
```

Not a bug — plain text has no markup to raise anything with. But it is
worth knowing before you export: all three of our text-shaped exporters
(TXT, Word and PDF) read chapters through the same block extractor, which
takes each element's text content. The characters survive; the raising does
not. A footnote marker that was a neat superscript becomes part of the
prose — our test sentence came back as "carries a footnote marker.1", the
note number glued to the full stop like a typo.

One form does survive plain text: Unicode's own superscript and subscript
characters, ² and ³ and their relatives, because they are characters rather
than markup. They are a narrow escape hatch, not a strategy — the set is
patchy, fonts skip them, and they are different characters to a search box.

## The spacing side effect: 27 px, 30 px, 27 px

Even when superscript survives intact, it leaves a mark on the page. The
default rendering raises the character's line box, and the line grows to
contain it. We measured it in Chromium 158: three copies of the same
paragraph in 18 px serif type with line-height 1.5. The plain copy's
baselines sit exactly 27 px apart, three gaps of 27. Add two superscript
markers and the gaps become 30, 30, 27 — the gap above each line carrying
a marker opens by 3 px, and the paragraph grows from 108 px to 114 px. If
a book's lines visibly open up around its note markers, this is the
mechanism doing it.

<figure>
<img src="/blog-media/superscript-in-epub/line-spacing-harness.png" alt="Three bordered cases of the same paragraph in Chromium. A — no superscript: four evenly spaced lines. B — default sup in line two: the superscripts 14 and 2 visibly push their lines apart. C — same sup with line-height: 0: spacing even again, superscripts still raised." width="720" loading="lazy" />
<figcaption>The measured harness: baseline gaps 27/27/27 without markers, 30/30/27 with default superscripts, 27/27/27 again with line-height: 0 applied.</figcaption>
</figure>

The fix is one stylesheet line, old as web typography:

```css
sup, sub { line-height: 0; }
```

With it, the raised character overlaps the leading instead of pushing it,
and the third copy of our paragraph came back to 108 px with gaps of
27/27/27 — identical to having no superscripts at all, except the
superscripts are still there. A book dense with note markers wants this
rule in its stylesheet.

## What a flattened book looks like to a validator: fine

Do not expect tooling to catch any of this. We ran the flattened
science-notes.epub through our EPUB validator and it
reported "No problems found" — correctly, at the level it checks, because a
span without a class is perfectly legal markup. Formatting loss is not a
structural fault, and no validator will tell you your footnote numbers have
quietly sat down.

<figure>
<img src="/blog-media/superscript-in-epub/validator-pass.png" alt="The validator's result panel: 'This EPUB is valid' with a green OK row reading 'No problems found. This EPUB is structurally valid.'" width="720" loading="lazy" />
<figcaption>The book with flattened superscripts passes validation — losing formatting breaks no rule.</figcaption>
</figure>

So the defence is upstream. If the manuscript still exists, apply
superscript with the writing tool's real controls — Word's superscript
button writes `w:vertAlign`, which translates to real elements — rather
than shrinking the font and nudging the baseline by hand. If only the EPUB
exists, the repair is a source-level edit: find the dead spans and re-mark
them as `sup` or `sub`. And know when you have outgrown the element —
a formula with stacked structure is [maths, not superscript](/blog/math-in-epub),
and a raised number that should open a note on tap needs
[footnote wiring](/blog/epub-footnotes), not just raising. The same
flattening story, told about italics instead, is in our post on
[lost italic formatting](/blog/epub-italics-lost).

The five-minute check is the practical takeaway. Convert a single chapter
with our [HTML to EPUB converter](/html-to-epub), open the result, and look
at what your pipeline did to one raised character. It will tell you which
spelling your book speaks — and whether your superscripts are structure or
just decoration waiting to be swept.
