---
title: 'Ebook index: making one work without page numbers'
excerpt: 'A print index dies with its page numbers the moment text reflows. How to build an ebook index out of links instead — tested live on our own tools.'
category: 'How-to'
ogImage: '/blog-og/ebook-index.png'
date: 2026-12-10
author:
  name: 'Shahid Ansari'
  initial: 'S'
tools:
  - epub-validator
  - html-to-epub
  - epub-to-pdf
howToTitle: 'How to build an index that works in an EPUB'
howTo:
  - t: 'Give every target a stable id'
    d: 'In each chapter file, put an id attribute on the paragraph or heading an entry should land on — names like id="term-kerning" that you will still recognise in six months.'
  - t: 'Write the index page as a list of links'
    d: 'Create an index file with one list item per entry, and make each href name the chapter file and the fragment together — chapter-001.xhtml#term-kerning — never the fragment alone.'
  - t: 'Declare the section'
    d: 'Wrap the list in a section with epub:type="index", put the file in the spine, and add an index entry to the landmarks nav so reading systems know where it is.'
  - t: 'Validate and tap-test'
    d: 'Run the finished book through an EPUB validator, then open it and tap entries — each one should land with its target paragraph on screen.'
faqs:
  - q: 'Does an ebook need an index at all when every reader has search?'
    a: 'Search finds strings; an index finds subjects. Searching a term returns every passing mention, while an index entry points at the one passage where the idea is actually explained, and it can gather synonyms a search would never connect. Fiction rarely needs one. Non-fiction that people consult in pieces — manuals, cookbooks, references — usually does.'
  - q: 'Can I keep the print page numbers in my ebook index?'
    a: 'Only by also shipping a page-list that maps where the print edition''s pagebreaks fall, which presumes a print-equivalent edition exists. Reader support for displaying those numbers is inconsistent, which is why forum threads keep reporting apps that show their own screen counts instead. Links to anchors are the version that works everywhere links work.'
  - q: 'What does epub:type="index" actually do?'
    a: 'It labels the section with machine-readable semantics from the EPUB Indexes vocabulary, so software can recognise the section as an index rather than an ordinary chapter. It does not make the links work — they already work as plain hyperlinks. Declaring it costs one attribute and keeps the book''s structure honest.'
  - q: 'Why did my index links die after I converted the book?'
    a: 'Because conversion splits and renames files. A link written as a bare fragment like #term-kerning only works while its target sits in the same file; once a converter splits the text into chapter files, the unchanged href points at the index''s own file, where the target no longer exists. We reproduced exactly this with our own HTML to EPUB converter in this post.'
  - q: 'Will a linked index survive conversion to PDF?'
    a: 'The words survive; the behaviour does not. In the test in this post the PDF carried zero link annotations, so every entry became dead text — and no page numbers appeared, because the entries never had any. A printed edition needs a page-number index made for its fixed pages, which is a separate piece of work.'
  - q: 'Can software generate the index for me?'
    a: 'It can insert the links once you have decided the entries, but deciding is editorial work: which mentions deserve an entry, under what name, with which cross-references. Automatically linking every occurrence of a word produces a concordance, not an index, and readers can already get that from search.'
draft: false
---

Here is a small cruelty of reflowable books: the index, the part of a manuscript that took the most patient work, is the part conversion destroys most completely. The question surfaces again and again on MobileRead and on Adobe's InDesign forum — a non-fiction book goes through EPUB export and the back matter comes out reading "kerning, 12" in a book that has no page 12, or the index links that worked in the PDF export arrive dead. People ask how to fix the ebook index, and most answers amount to "delete it".

That advice is half right. The print index is beyond saving. But the thing a print index *does* — take a reader from a topic to the passage that treats it — works better in an ebook than on paper, because an ebook can make the jump itself. You just have to build the index out of the material the format actually honours, which is links, not numbers.

This post walks through doing that, with a book built by hand and pushed through our own tools along the way — including one of our converters breaking index links in a way worth understanding before you trust any converter with yours.

## Why the print index dies in reflow

A print index is a table of page references, and a reflowable EPUB has no pages — it has text that falls into whatever pages the reader's font size, margins and screen happen to produce tonight. We have covered [why page numbers don't exist](/blog/why-page-numbers-dont-exist-in-epub) in reflowable books; the index is simply the apparatus built most heavily on top of the thing that is gone.

So "kerning, 12" fails twice. There is no page 12 to turn to, and even if the app shows something called page 12, it is a screen count that changes when the font does. Every route to a working ebook index starts by accepting that the number column is dead weight.

## What the format offers, and what actually works

The EPUB specification is not silent on any of this — it offers three mechanisms with very different levels of real-world support.

| Mechanism | What it needs | What you get |
|---|---|---|
| `page-list` nav | A print-equivalent edition, plus markers where its pagebreaks fall | Print page numbers readers *may* surface |
| `epub:type="index"` semantics | One attribute on the section | A machine-readable label, nothing visible |
| Ordinary links to anchors | Anchors in the text, hrefs in the index | Entries that jump to the passage, everywhere |

The [page-list navigation element](https://github.com/w3c/epub-specs/blob/main/epub33/core/index.html) is the official home for print page numbers — the spec's own example titles it "Pagebreaks of the print version, third edition", which says plainly what it presumes: a specific print edition whose pagination you are mirroring. MobileRead threads have reported for years that several readers ignore it and display their own generated counts, and that matches its design — it is an overlay for citation, not a thing you can point an index entry's number at and trust.

The index semantics come from a full IDPF specification, EPUB Indexes 1.0, whose vocabulary — `index`, `index-term`, `index-group` and friends — survives in the [structural semantics vocabulary](https://github.com/w3c/epub-specs/blob/main/wg-notes/ssv/index.html), where `index` is defined as "a navigational aid that provides a detailed list of links to key subjects, names and other important topics covered in the work". Note the load-bearing word: *links*. Even the spec written specifically for indexes defines the thing in terms of the third mechanism.

And the third mechanism is the one that needs no support matrix at all. A hyperlink from an index entry to an anchor in a chapter is the same machinery as a working table of contents. If the book opens, it works.

## Build the ebook index as links

To prove the happy path end to end, I built a three-chapter EPUB by hand — 3,171 bytes, six typographic terms — and gave each term's paragraph an id:

```html
<p id="term-kerning">Kerning is the adjustment of space
between a particular pair of letters…</p>
```

The index is one more chapter, a plain list where every entry is a link naming the file *and* the fragment, wrapped in the declared section:

```html
<section epub:type="index">
<ul>
<li><a href="chapter-001.xhtml#term-kerning">kerning</a></li>
<li><a href="chapter-002.xhtml#term-leading">leading</a></li>
…
</ul>
</section>
```

The file sits last in the spine, and the landmarks nav gets an `epub:type="index"` entry pointing at it, so a reading system that offers a "go to index" affordance can find it. Our validator accepts the result without complaint:

<figure>
<img src="/blog-media/ebook-index/linked-index-validates.png" alt="The epub.studio EPUB validator's report: a pink check mark above 'This EPUB is valid' and the line 'OK — No problems found. This EPUB is structurally valid.'" width="760" loading="lazy" />
<figcaption>The hand-built 3,171-byte linked-index book passing our EPUB validator.</figcaption>
</figure>

Then the part that matters: does tapping an entry land somewhere useful? Loaded into a browser engine, a click on the "pilcrow" entry navigated to `chapter-003.xhtml#term-pilcrow` with the target paragraph sitting in the viewport — measured, not assumed. That is the entire trick. No page numbers were harmed because none were involved.

The steps, condensed: give every target an id · write the index as file-plus-fragment links · declare the section and the landmark · validate, then tap-test.

## Where index links go to die

Now the honest section, because two of our own tools show the failure modes first-hand.

First, conversion that splits files. I wrote a single 590-byte HTML manuscript with three h1 sections, ids on the term paragraphs, and an index whose links used bare fragments — `href="#term-kerning"` — which is correct *for a single file*. Our [HTML to EPUB converter](/html-to-epub) turned it into a tidy 3,586-byte book, splitting at each h1 into chapter-001 through chapter-003. The ids survived the split. The hrefs did not get rewritten to follow them:

```html
<!-- chapter-003.xhtml, after the split -->
<li><a href="#term-kerning">kerning</a></li>
<!-- …but #term-kerning now lives in chapter-001.xhtml -->
```

Every index link now points inside the index's own file, where no target exists, so every one of them is dead — in a book that validates and reads perfectly otherwise. That is not a quirk of our converter so much as the standard hazard of the whole category: splitting and renaming is what EPUB conversion *is*, and fragment links are what it silently breaks. The same mechanism, from the merge direction, is dissected in our post on [EPUB links not working](/blog/epub-links-not-working). The practical rule: build index links only once the book's files have their final names — index last, convert first.

<figure>
<img src="/blog-media/ebook-index/html-to-epub-index.png" alt="The epub.studio HTML to EPUB tool's finished state: a pink check mark above 'Your EPUB is ready', the line 'indexed.epub · 4 KB · never left your device', and a Style it before downloading button." width="760" loading="lazy" />
<figcaption>The 590-byte indexed manuscript converting cleanly — with every index link quietly orphaned by the chapter split.</figcaption>
</figure>

Second, the print round trip. Pushing the *working* linked-index book through our [EPUB to PDF converter](/epub-to-pdf) produced a 5,091-byte, four-page PDF in which every index entry is present as text — and the file carries zero link annotations, counted in the decompressed PDF streams. The index arrives as a list of bare words pointing at nothing, on pages that now *do* have numbers it knows nothing about. A linked ebook index does not become a print index by being printed; if a paper edition is in your future, its page-number index is a separate job done against the fixed layout.

<figure>
<img src="/blog-media/ebook-index/linked-index-to-pdf.png" alt="The epub.studio EPUB to PDF tool's finished state: a pink check mark above 'Your PDF is ready', the line 'linkedindex.pdf · 5 KB · never left your device', and a Download PDF button." width="760" loading="lazy" />
<figcaption>The linked-index book as a 4-page PDF: the entries survive as text, the links do not — 0 link annotations in the output.</figcaption>
</figure>

## Whether yours is worth building

Be realistic about the candidates. A novel does not need an index, and search has genuinely replaced the concordance-style index that merely lists where words appear. What search cannot replace is judgement — the index that knows "leading" and "line spacing" are one topic, that sends you to the explanation rather than the eleventh passing mention. If your book is the kind people consult in pieces, that judgement is worth shipping, and links are how it survives reflow.

The workflow is unglamorous: ids in the chapters, file-plus-fragment hrefs in the list, one `epub:type` attribute, and the discipline to do it after the files stop moving. Hand-editing a finished EPUB for this is exactly the Sigil-class job it sounds like — and when you are done, drop the book on our [EPUB validator](/epub-validator) and then tap your way down the entries. The validator confirms the container survived your editing; your thumb confirms the index actually indexes.
