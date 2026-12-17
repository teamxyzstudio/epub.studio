---
title: 'Block quotes in EPUB: why the indent disappears'
excerpt: 'Block quotes in EPUB keep arriving flush left, dressed as body text. Where a quote''s indent really lives, which channel survives, and how to check yours.'
category: 'Typesetting'
ogImage: '/blog-og/epub-block-quotes.png'
date: 2026-12-17
author:
  name: 'Mofid Ansari'
  initial: 'M'
tools:
  - markdown-to-epub
  - docx-to-epub
  - epub-to-docx
faqs:
  - q: 'Does EPUB support block quotes at all?'
    a: 'Yes, fully. EPUB chapters are XHTML, and the blockquote element is ordinary XHTML — readers inset it and often style it distinctly. When a quote arrives flush left in an ebook, the element is almost always missing from the file, not unsupported by the format.'
  - q: 'Is a block quote the same as an indented paragraph?'
    a: 'Visually yes, structurally no. An indented paragraph is a styling decision attached to an ordinary paragraph, and styling is exactly what conversion pipelines strip or rewrite. A blockquote element is structure: it says this text is quoted from another source, and converters that drop styling still carry structure through.'
  - q: 'Why did my quotes turn italic after converting?'
    a: 'Because some converter or reading app decided quotes should be italic. Italics on a block quote are usually a stylesheet opinion, not part of your text — our own generated books style blockquote elements in italic too, and our EPUB to Word converter writes the italics into the characters themselves. If the quote was not italic in your manuscript, the pipeline added it.'
  - q: 'How can I check whether my EPUB really contains blockquote elements?'
    a: 'Rename a copy from .epub to .zip, unzip it, and open a chapter file from the text folder in any editor. A real block quote reads <blockquote> around the passage. If you find only <p> tags where your quotes should be, the inset is gone from the file and no reader setting will bring it back.'
  - q: 'Will my block quotes look the same on every ereader?'
    a: 'No. The blockquote element tells a reader what the passage is, and each reading app applies its own stylesheet to it — one insets both sides, another adds a border or italics. We have not tested specific devices for this article, but the practical rule holds everywhere: with the element present the quote is at a reader''s mercy for styling only; without it the quote is not distinguishable at all.'
draft: false
---

The complaint has been filed for over a decade, in almost the same words each time. On the Scrivener forums: compile to EPUB and the block quotes lose their indent. On MobileRead: calibre's conversion re-indents or flattens quoted passages. On Adobe's InDesign forum: export ignores the indents. The manuscript had proper block quotes in EPUB terms — inset both sides, set off from the narration — and the converted book shows the quoted letter, the song lyric, the regulation, all flush left, dressed exactly like the paragraph before it. The reader can no longer tell who is speaking.

The text never goes missing. What goes missing is the *indent*, and the reason is that an indent is not one thing. It can live in three different places in a manuscript, and conversion treats the three completely differently.

## An indent has three places to live

**In the characters.** Tabs, or a run of spaces, at the start of each quoted line. This is the oldest habit and the first to die: HTML-based formats collapse runs of whitespace during rendering, so the bytes can survive the conversion and still produce no visible inset. A plain .txt manuscript has only this channel, which is why [converted text files](/blog/epub-paragraph-indents) carry no quotes at all — the whitespace mechanics are a story of their own.

**In the formatting.** Word's Quote style, the indent markers on the ruler, a CSS class like `.pull`, an inline `style` attribute. The quote is an ordinary paragraph wearing an inset. This is the channel most manuscripts actually use — and it is the one converters strip, because style information is precisely what a conversion pipeline rewrites, discards, or fails to recognise.

**In the structure.** The HTML `blockquote` element. The [WHATWG HTML specification](https://html.spec.whatwg.org/multipage/grouping-content.html#the-blockquote-element) defines it in one sentence: "The blockquote element represents a section that is quoted from another source." It carries no geometry at all — no indent width, no italics. It says what the text *is*, and every renderer downstream decides how a quotation should look. That indirection is exactly what survives.

EPUB sits at the end of this chain. Chapters are XHTML, so a book either contains `blockquote` elements or it does not. Everything else — tabs, ruler settings, classes — has to be translated into that element on the way in, or the quote arrives as a plain paragraph.

## One manuscript, three converters, live

We ran the same short manuscript — two quoted passages from a lighthouse keeper's log — through three of our own converters in a real browser session for this article, then unzipped each result and read the chapter markup.

**Markdown kept everything.** The `>` marker is CommonMark's [block quote syntax](https://spec.commonmark.org/0.31.2/#block-quotes), and our Markdown converter turned both quotes into real `<blockquote>` elements — including the two-paragraph quotation, which arrived as two `<p>` elements still wrapped in one `blockquote`. 647 bytes of Markdown became a 2,948-byte EPUB with the structure intact.

**Word lost both quotes.** The .docx carried one passage in a Quote paragraph style and the other indented with the ruler, the two ways a Word manuscript normally does it. Our [Word converter](/docx-to-epub) flattened both to bare `<p>` elements — no inset, no italics, indistinguishable from the narration on either side. That is not carelessness so much as a default: the conversion library underneath (mammoth) maps "some common .docx styles to HTML elements", as [its own documentation](https://github.com/mwilliamson/mammoth.js/blob/master/README.md) puts it — headings, lists, footnotes — but Quote is not among them, we pass no custom mapping, and direct ruler formatting is ignored by design. The fixture here was hand-built, but it names its styles exactly as Word does, which is all the style map looks at.

<figure>
<img src="/blog-media/epub-block-quotes/docx-to-epub-run.png" alt="The docx-to-epub tool's finished state: a check mark, the heading Your EPUB is ready, and the line quotebook.epub, 3 KB, never left your device." width="762" height="301" loading="lazy" decoding="async" />
<figcaption>The live /docx-to-epub run on quotebook.docx (3,418 B in, 2,861 B out). The conversion succeeds — it is the quote structure that does not come along.</figcaption>
</figure>

**HTML split the difference.** A `<blockquote>` in the source file came through untouched. A `<div class="pull">` styled by the page's stylesheet, and a paragraph indented by an inline `style` attribute, both lost everything: our sanitiser strips classes, style attributes and stylesheets on the way in, so both passages render as ordinary paragraphs. Same page, same visual inset in a browser — opposite fates, decided entirely by which channel held the indent.

Rendered side by side at phone width, the difference is not subtle. The Markdown-built book shows both quotations inset 32 pixels on each side and italicised; in the Word-built book the same sentences run the full 324-pixel measure, and nothing marks them as quoted:

<figure>
<img src="/blog-media/epub-block-quotes/markdown-vs-docx-render.png" alt="Two phone-width book pages side by side. Left, from Markdown: two quoted passages visibly inset and italicised between body paragraphs. Right, from Word: the same passages flush left at full column width, identical to the surrounding body text." width="1600" height="1280" loading="lazy" decoding="async" />
<figcaption>The same manuscript built by /markdown-to-epub (left) and /docx-to-epub (right), rendered at 360 px in Chromium. Left: quotes inset 32 px per side. Right: the quotes are body text.</figcaption>
</figure>

| Where the indent lived | Example | After conversion to EPUB |
|---|---|---|
| Characters | Tabs or spaces per line | Bytes may survive; rendering collapses them |
| Formatting | Word Quote style, ruler indent, CSS class, inline style | Stripped — quote becomes a plain paragraph |
| Structure | `blockquote` element (Markdown `>`) | Survives, with paragraph breaks intact |

## The round trip rewrites the quote

Going the other way is not a mirror. We fed the Markdown-built book to our [EPUB to Word converter](/epub-to-docx) and read the resulting document.xml. The quotes did come back inset — a half-inch left indent — so the geometry survives this direction. But three quiet rewrites happened on the way.

The indent came back as direct formatting, not as Word's Quote style, so the output is a paragraph that merely *looks* quoted. The text came back italic — `<w:i/>` on every run — although the manuscript never italicised it; that is our pipeline's own stylesheet opinion (`blockquote { font-style: italic }` ships in every book we generate) baked into the characters. And the two-paragraph quotation came back as one fused paragraph, because our extractor reads a blockquote's text as a single block. Three channels in, one degraded channel out.

Then the full circle: converting that Word file back to EPUB produced a book with zero `blockquote` elements. The quote is now a flat paragraph wearing `<em>` tags — italics that our own tools invented two conversions ago, [emphasis markup](/blog/epub-italics-lost) standing in for structure that is gone. Each hop looked harmless. The pair of them deleted the quotation.

## Keeping quotes quoted

The practical rules fall straight out of the mechanism. If your route to EPUB passes through Markdown, use `>` and the quotes are safe — that is the strongest reason we know to draft in it, and it is why the [Markdown to EPUB converter](/markdown-to-epub) is the one tool in our set that gets block quotes completely right, paragraph breaks included. If your route passes through Word — ours or anyone's — check the output rather than trusting the input: rename a copy of the EPUB to .zip, open a chapter file, and search for `blockquote`. Finding only `<p>` where your quotations should be is a thirty-second diagnosis that no amount of squinting at a reader app will give you, because a reader may re-style quotes it does find.

And treat any styling you see on a surviving quote — the inset width, the italics — as the renderer's opinion, not your manuscript's. The element is the only part you own.
