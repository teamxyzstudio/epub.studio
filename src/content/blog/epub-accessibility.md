---
title: 'EPUB accessibility metadata: what it is and how to add it'
excerpt: 'EPUB accessibility metadata explained: the three required schema.org properties, what the European Accessibility Act asks, and how to add them by hand.'
category: 'How-to'
ogImage: '/blog-og/epub-accessibility.png'
date: 2026-12-14
author:
  name: 'Shahid Ansari'
  initial: 'S'
tools:
  - epub-validator
  - epub-metadata-editor
howToTitle: 'How to add accessibility metadata to an EPUB'
howTo:
  - t: 'Open the package document'
    d: 'An EPUB is a ZIP archive. Unzip it, open META-INF/container.xml, and follow its full-path attribute to the .opf file — that is where the metadata lives.'
  - t: 'Add the three required properties'
    d: 'Inside the metadata element, add meta elements for schema:accessMode, schema:accessibilityFeature and schema:accessibilityHazard — one value per element, repeated as needed.'
  - t: 'Add the summary and sufficient modes'
    d: 'Add schema:accessibilitySummary as one or two plain sentences, and schema:accessModeSufficient naming the mode that carries the whole book. State deficiencies as plainly as features.'
  - t: 'Re-zip and validate'
    d: 'Zip the folder back up with the mimetype file first and uncompressed, then run the result through a validator to confirm the book is still structurally sound.'
faqs:
  - q: 'Does adding accessibility metadata make an EPUB accessible?'
    a: 'No. The metadata describes the book so that stores, libraries and readers can judge whether it suits them; it changes nothing about the content itself. A book with missing alt text and no heading structure stays exactly as inaccessible after you declare its properties. The metadata is the label, not the repair.'
  - q: 'Do bookstores and libraries actually read this metadata?'
    a: 'The schema.org block in the package document is the machine-readable layer that retail and library systems consult when a listing shows accessibility details, and the European Accessibility Act''s discoverability requirement targets exactly that layer. A book with no block gives those systems nothing to show. Whether a particular store surfaces the information is the store''s choice — but a blank can only stay blank.'
  - q: 'Does the European Accessibility Act apply to ebooks?'
    a: 'Yes — e-books are named in the act alongside dedicated e-reading devices and software. The act was enacted on 27 June 2019 and applies from 28 June 2025, and one of its requirements for ebooks is exactly this: making accessibility features discoverable through metadata. How it lands on any individual catalogue is a question for the retailer or a lawyer, not a blog.'
  - q: 'What does accessibilityHazard none actually mean?'
    a: 'It is a positive claim that the content contains no flashing, motion-simulation or sound hazards — the three hazard families the vocabulary tracks. Leaving the property out says something different: nobody has assessed it. For a text-only book, none is easy to state truthfully; for a book with video, check before you claim it.'
  - q: 'Can I claim WCAG conformance in the metadata?'
    a: 'Only through a separate property, dcterms:conformsTo, whose value must exactly match a defined string such as EPUB Accessibility 1.1 - WCAG 2.2 Level AA. That string is a conformance claim, and it should follow a real evaluation of the book against WCAG — not accompany a block of discoverability metadata you added in an afternoon. The five schema.org properties carry no conformance meaning on their own.'
  - q: 'Why did my conversion tool not add accessibility metadata?'
    a: 'Most converters, ours included, write only the core package metadata — title, language, identifier. The accessibility properties assert editorial facts a converter cannot fully judge: whether image descriptions are meaningful, whether embedded media flashes, what a fair summary of the book''s accessibility would say. Rather than guess, most tools write nothing, which is why the block is almost always added by a person.'
draft: false
---

Since 28 June 2025, ebooks sold in the European Union fall under the
European Accessibility Act, and a question that used to live in publisher
accessibility teams now lands on anyone with a backlist: is your EPUB
accessible, and how would a bookstore even know? The first half of that
question is about content. The second half is about EPUB accessibility
metadata — a short block of declarations inside the book that stores,
libraries and school systems read so they can tell a buyer what the book
supports before money changes hands.

Almost no converted EPUB has that block. We checked ours.

<div class="callout">
<div class="callout-kicker">The short answer</div>
EPUB accessibility metadata is a set of <strong>schema.org properties in the
package document</strong> — the <code>.opf</code> file. Three are required by
the EPUB Accessibility specification (<code>accessMode</code>,
<code>accessibilityFeature</code>, <code>accessibilityHazard</code>) and two
more are recommended. They are plain XML lines you can add with any text
editor. They describe the book; they do not repair it.
</div>

## Five properties, three of them required

The current rulebook is [EPUB Accessibility 1.1](https://www.w3.org/TR/epub-a11y-11/),
a W3C recommendation. Its discoverability section is blunt: all EPUB publications "MUST include …
accessibility metadata in the package document that exposes their accessible
properties, regardless of whether the publications also meet the
accessibility or optimization requirements" — the vocabulary being
schema.org's. An inaccessible book is supposed to say so too. The five properties:

| Property | Status | The question it answers |
|---|---|---|
| `accessMode` | Required | Which senses does consuming this content need — textual, visual, auditory, tactile? |
| `accessibilityFeature` | Required | What helps — alt text, a table of contents, structural navigation, display transformability? |
| `accessibilityHazard` | Required | Does anything flash, simulate motion, or make sound? `none` is the explicit all-clear |
| `accessibilitySummary` | Recommended | One or two human-readable sentences — including known deficiencies |
| `accessModeSufficient` | Recommended | Which single mode, or combination, is enough to get the whole book? |

The distinction between the first and the last matters more than it looks.
`accessMode` lists every sense the content engages — a novel with
photographs is `textual` and `visual`. `accessModeSufficient` says what you
can get by with: if every photograph carries a real description, `textual`
alone is sufficient. One lists ingredients, the other names a workable meal.

All five live in the same place: inside `<metadata>` in the package
document, next to the title and language, in the `.opf` file that the
[anatomy of an EPUB](/blog/what-is-inside-an-epub) post walks through. No
new files, no manifest entries — just `<meta property="schema:…">` lines.

## What the Accessibility Act changed

Nothing about the format. The European Accessibility Act was enacted on
27 June 2019 and applies from 28 June 2025, and the W3C's own
[mapping of the act to EPUB](https://www.w3.org/TR/epub-a11y-eaa-mapping/)
concludes that the EPUB standard already meets the act's technical
requirements for e-books. One of those requirements is the reason this post
exists: making ebooks accessible includes "making them discoverable by
providing information through metadata about their accessibility features"
— which the mapping points squarely at the discoverability section above.

So the pieces were in place years before the deadline. What the deadline
changed is who gets asked. Retailer onboarding forms, library procurement
and distributor spreadsheets now have accessibility columns, and a book
whose package document says nothing has no answer to put in them.

## A converted EPUB ships with none of it

Here is the complete metadata block of an EPUB our own
[/txt-to-epub](/txt-to-epub) produced today — `specimen.txt`,
1,550 bytes in, `specimen.epub`, 5,187 bytes out:

```xml
<metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
  <dc:identifier id="bookid">urn:uuid:ca57bc3f-…</dc:identifier>
  <dc:title>Specimen</dc:title>
  <dc:creator>Unknown</dc:creator>
  <dc:language>en</dc:language>
  <meta property="dcterms:modified">2026-12-14T15:43:33Z</meta>
</metadata>
```

Five lines. Identifier, title, creator, language, modification date — the
structural minimum, and not one accessibility property. That is not a
quirk of this converter: the OPF template in our conversion engine simply
has no accessibility branch to take, and the same is true of most
generators. A converter would have to assert facts it cannot judge —
whether the alt text it copied is meaningful, whether anything in the
media flashes — so it stays silent, and the silence propagates into every
catalogue the file reaches.

The books this specification imagines are mostly EPUB 3, and that is worth
a line if your backlist is old: the spec applies to any version, but notes
that EPUB 2 "does not support the refines attribute", so some expressions
get ambiguous there. For files that old, re-converting to EPUB 3 first is
the cleaner path.

## Adding the accessibility metadata by hand

The block is small enough that a text editor is a perfectly serious tool.
We took that same converted specimen and did it, start to finish.

Unzip the EPUB (it is a ZIP archive — rename to `.zip` if your unzipper
is fussy), open `META-INF/container.xml`, and follow its `full-path`
attribute to the package document. Ours is `OEBPS/content.opf`. Then add
the properties inside `<metadata>`. For a reflowable, text-only book, a
truthful block looks like this — it is the exact one we added:

```xml
<meta property="schema:accessMode">textual</meta>
<meta property="schema:accessModeSufficient">textual</meta>
<meta property="schema:accessibilityFeature">tableOfContents</meta>
<meta property="schema:accessibilityFeature">readingOrder</meta>
<meta property="schema:accessibilityFeature">structuralNavigation</meta>
<meta property="schema:accessibilityFeature">displayTransformability</meta>
<meta property="schema:accessibilityHazard">none</meta>
<meta property="schema:accessibilitySummary">Reflowable text-only
publication with a table of contents and heading structure. No images,
audio, video, or flashing content.</meta>
```

One value per element — repeat the element rather than comma-separating.
Every feature named there is checkable in the file itself: the nav document
is the table of contents, the spine is the reading order, the chapters use
real headings, and the stylesheet sizes text in relative units, which is
what makes the display transformable. That is the discipline the whole
block runs on: claim what you can point at.

Re-zipping is the step that breaks people. The `mimetype` file must be the
first entry in the archive and stored uncompressed — the same rule that
bites every hand-edited EPUB. Our patched book went from 1,314 to 1,980
bytes of package document, 5,382 bytes zipped, and the validator had no
complaints:

<figure>
<img src="/blog-media/epub-accessibility/validator-accessbook.png" alt="The epub.studio validator report for accessbook.epub: a pink tick above the heading 'This EPUB is valid' and one OK line reading 'No problems found. This EPUB is structurally valid.'" loading="lazy" />
<figcaption>The hand-patched accessbook.epub through the live epub.studio validator — the added metadata block keeps the book structurally valid.</figcaption>
</figure>

## It survives editing — but nothing checks it

A reasonable worry: will the next tool that touches the book eat the block?
Tools that regenerate the package document from scratch can. So we ran the
patched book through our own [metadata editor](/epub-metadata-editor) and
compared package documents afterwards, byte for byte. Identical. The editor
rewrites the Dublin Core fields it knows about and leaves everything else
exactly where it found it — which is the polite behaviour, and worth
verifying in any tool you rely on before trusting it with a labelled book.

<figure>
<img src="/blog-media/epub-accessibility/metadata-editor-accessbook.png" alt="The epub.studio metadata editor done panel: a pink tick above 'Your updated EPUB is ready', the line 'accessbook.epub · 5 KB · never left your device', and a Download EPUB button." loading="lazy" />
<figcaption>accessbook.epub round-tripped through the live epub.studio metadata editor — 5,382 bytes in, 5,384 out, package document unchanged to the byte.</figcaption>
</figure>

The flip side deserves equal honesty: nothing ordinary checks the block.
Our own validator reads the mimetype, the container, the manifest, the
spine and the core Dublin Core fields — it neither requires accessibility
metadata nor warns when a book has none, and a structural pass says nothing
about whether your declarations are true. The tool built for that is
[Ace, the DAISY Consortium's accessibility checker](https://github.com/daisy/ace),
which evaluates an EPUB against the accessibility specification itself.
Metadata you can write in an afternoon; verifying the book behind it is
Ace's job, plus your own.

## What the metadata cannot do

It cannot fix anything. A book with bare `<img>` tags does not become
perceivable because its package document now says `textual` — the
[alt text work](/blog/epub-alt-text) is still the work. Declaring
`structuralNavigation` does not create headings. The metadata is read by
machines that take you at your word, which cuts both ways: a false claim is
worse than no claim, because the reader who relied on it finds out
mid-book.

It is also not a conformance badge. Stating that a book meets WCAG happens
through a different property — `dcterms:conformsTo`, with an exact string
such as `EPUB Accessibility 1.1 - WCAG 2.2 Level AA` — and that claim is
supposed to sit on top of a real evaluation. Leave it out until one has
happened. The five discoverability properties, truthfully filled, are the
honest middle ground: they say what the book is, including what it lacks,
and the `accessibilitySummary` is explicitly meant to name deficiencies,
not advertise around them.

Start with the book you actually have. Unzip it, read the package document,
and write down what is true — then run the result through the
[EPUB validator](/epub-validator) to make sure the book you labelled is
still a book that opens. Fifteen minutes, eight lines of XML, and the next
accessibility column in a spreadsheet has an answer instead of a blank.
