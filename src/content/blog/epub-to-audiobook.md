---
title: 'EPUB to audiobook: what actually works'
excerpt: 'Turning an EPUB to audiobook is text extraction plus a voice. The routes that genuinely work, what each one costs, and what leaks into the narration.'
category: 'How-to'
ogImage: '/blog-og/epub-to-audiobook.png'
date: 2026-12-02
author:
  name: 'Mofid Ansari'
  initial: 'M'
tools:
  - epub-to-txt
  - epub-metadata-editor
howToTitle: 'How to turn an EPUB into an audiobook with a local TTS tool'
howTo:
  - t: 'Start from a DRM-free EPUB'
    d: 'A store book locked with DRM cannot be opened by any of these tools. Use a book you have as a plain, openable EPUB file.'
  - t: 'Fix the title and author metadata'
    d: 'The converters copy the EPUB''s metadata into the audiobook file, so whatever the book claims to be called is what your player will show.'
  - t: 'Run a converter that reads the EPUB directly'
    d: 'A tool like audiblez or epub_to_audiobook walks the book chapter by chapter and synthesises each one into its own audio file.'
  - t: 'Check the chaptering and trim what you do not want read'
    d: 'Listen to the first minutes: front matter, headings and notes all get narrated unless you use the tool''s skip options or cut them beforehand.'
faqs:
  - q: 'Can this site convert an EPUB to MP3 for me?'
    a: 'No. The tools here run entirely in your browser and none of them produces audio. What the site can do is the first half of the job — extract the book''s plain text, locally, so you can feed it to whatever voice you choose. The speech synthesis itself needs a TTS tool or service.'
  - q: 'Will the result sound like a real audiobook narrator?'
    a: 'It will sound like a clear, steady reading, not a performance. A speech model reads sentence by sentence: it does not do character voices, comic timing, or the pause before a reveal. Modern neural voices are far past the robotic era, but a narrator interprets a book and a model only pronounces it.'
  - q: 'Why do these converters produce one audio file per chapter?'
    a: 'Because the EPUB hands them the book that way. Each chapter in an EPUB is its own document, listed in reading order, so the converter synthesises each one separately and then either leaves them as numbered files or binds them into a single M4B audiobook with chapter markers.'
  - q: 'Why won''t any of this work on my Kindle or Apple Books purchases?'
    a: 'Store books are usually locked with DRM, and a converter cannot read an encrypted book any more than a stranger''s app can. These routes work on DRM-free files: your own manuscripts, public-domain books, and purchases from stores that sell plain EPUB. Removing DRM is not something these tools do.'
  - q: 'Do some EPUBs already contain narration?'
    a: 'Yes — the format has a feature called Media Overlays, where the publisher ships pre-recorded human audio synchronised with the text, so a reading app can highlight words as they are spoken. It is the opposite of text-to-speech: a human performance added at publishing time, mostly used in children''s books and accessible editions.'
  - q: 'How long does converting a whole book take?'
    a: 'It depends almost entirely on hardware. The audiblez project quotes about 600 characters per second on a data-centre GPU — around five minutes for a short novel — and about 60 characters per second on a laptop CPU, which turns the same book into an hour of waiting. Cloud engines shift that work to a server, at the cost of uploading your text.'
---

Type "epub to audiobook" into a search engine and the results are nearly all
subscription text-to-speech services competing to upload your book. What none
of those pages says is how simple the mechanism underneath actually is: an
EPUB is structured text, an audiobook is that text spoken, and every tool in
this market — free or paid, local or cloud — is doing the same two steps.
Extract the text. Feed it to a voice.

Once you see the job that way, the decisions get easier. You are not choosing
a magic converter; you are choosing where the text extraction happens, whose
voice reads it, and whether your book leaves your machine on the way.

<div class="callout">
<div class="callout-kicker">The short answer</div>
Yes, an EPUB can become a listenable audiobook today, free, on your own
computer — open-source tools like <strong>audiblez</strong> read the EPUB
chapter by chapter and write an M4B audiobook with a neural voice. What you
get is a clear reading, not a performance, and anything odd in the book's
structure — front matter, headings, footnotes — gets read aloud too unless
you deal with it first.
</div>

## Two different wishes hide in one search

People typing this query want one of two things, and they need different
answers.

The first wish is *hear this book now*. That is not a conversion job at all —
it is a read-aloud feature, and most reading apps and operating systems ship
one in some form. Nothing is produced; the app speaks the page you are on,
and when you close it there is no file. If that is all you need, you do not
need anything on this page.

The second wish is *produce an audio file* — something with chapters that
plays in a podcast or audiobook app, survives aeroplane mode, and syncs
position. That is a real conversion with real output, and it is the job the
rest of this article is about.

## An audiobook generator is a text extractor with a voice

Here is the pipeline every one of these tools runs, whatever its marketing
says: open the EPUB (a zip archive of chapter documents, if you have never
looked inside one), walk the chapters in reading order, strip the HTML markup
from each one, and push the remaining plain text through a speech model in
chunks.

We can show the first half of that concretely, because this site ships a text
extractor. We ran our own EPUB to TXT converter on
`specimen.epub`, the 5,183-byte test book this blog uses for every
demonstration. Out came `specimen.txt`: **1,582 bytes — 273 words on 35
lines**. That residue is the entire raw material of any audiobook made from
this book.

<figure>
<img src="/blog-media/epub-to-audiobook/epub-to-txt-specimen.png" alt="Epub Studio's EPUB to TXT tool showing a finished conversion: 'Your text file is ready', specimen.txt · 2 KB · never left your device, with a Download TXT button." width="100%" loading="lazy" />
<figcaption>Our /epub-to-txt tool after converting test-fixtures/specimen.epub — 5,183 bytes of EPUB in, a 2 KB plain-text file out, extracted in the browser.</figcaption>
</figure>

What is *in* those 1,582 bytes is the part nobody warns you about. The file
begins:

```
Specimen
by Unknown



THE CONVERSION SPECIMEN



CHAPTER 1: WHAT THIS FILE IS
```

Every line of that would be narrated. The title, the author credit, the
half-title page, the chapter heading — a voice reads them all in the same
even tone as the prose, because in plain text nothing marks them as anything
else. And everything that was not text is simply gone: the 452-byte
stylesheet, the navigation file, the cover. A speech model never sees any of
it.

## What leaks into the narration — and what vanishes

The extraction step has two failure modes, and they point in opposite
directions.

**Things you did not want read get read.** Front matter, copyright pages,
tables of contents, running heads, footnotes. This is such a universal
problem that the dedicated tools have grown flags for it — the
epub_to_audiobook project ships an option for removing endnotes, and its
documentation is honest that chapter
detection "may not work perfectly for all EPUB files". A footnote that
interrupts a sentence in print interrupts it far worse in your ears.

**Things you wanted are not there.** Images disappear entirely — including
their descriptions. A chart, a map, a photograph with a caption that matters:
none of it reaches the voice. This is worth knowing if you care about
accessible reading, because it is exactly where TTS conversion differs from a
screen reader, which *does* speak an image's [alt text](/blog/epub-alt-text)
when the book carries it. And a book whose pages are pictures of text — a
common result of certain scans and comic files, the problem behind
[text that cannot be selected](/blog/epub-text-not-selectable) — extracts to
almost nothing. No text, no audiobook.

Tables, for completeness, do the worst of both: the cell text survives, the
row-and-column meaning does not, and the narration becomes a list of numbers
with no grammar.

## The routes from EPUB to audiobook, compared honestly

| Route | What you get | What it costs you |
|---|---|---|
| Local open-source tool | M4B or per-chapter files, on your machine, free | A command line, a Python install, and real synthesis time on a CPU |
| Cloud TTS service | Convenience and often the most polished voices | Your book's text is uploaded, and pricing is usually per character or subscription |
| Read-aloud feature in an app | Instant listening, zero setup | No file: nothing to keep, move, or play elsewhere |

The local route is more capable than most people expect.
[audiblez](https://github.com/santinic/audiblez) reads an EPUB and produces
"a `book.m4b` file with the whole book" using the Kokoro-82M speech model; it
runs on an ordinary CPU and its README quotes the honest arithmetic — about
600 characters per second on a data-centre GPU (a short novel in roughly five
minutes) against about 60 characters per second on a laptop CPU (the same
book in about an hour). Our 273-word specimen would synthesise in under half
a minute even on the slow path; at that same quoted rate, a 90,000-word novel
— call it 500,000 characters — is a little over two hours of CPU time. The
tool needs `espeak-ng` and `ffmpeg` installed, which is the honest price of
free.

[epub_to_audiobook](https://github.com/p0n1/epub_to_audiobook) takes the
other shape: "each chapter in the EPUB file is converted into a separate MP3
file", aimed at audiobook-server setups, with a choice of engines from fully
local ones to cloud voices from Microsoft and OpenAI. The engine choice *is*
the privacy choice: a local model never transmits a word, while every cloud
engine necessarily receives the full text of whatever you feed it. Neither is
wrong. One of them is just not private, and the tools' own documentation is
matter-of-fact about which is which.

The cloud services that dominate the search results are the same pipeline
with a web form in front and a meter attached. Voice quality is often
excellent; whether that is worth a per-character price on a 500,000-character
novel is a question their pricing pages answer better than we can — check
them before uploading anything.

## Prepare the book before you feed it

Ten minutes of preparation beats an hour of re-synthesis. In order:

1. **Start from a DRM-free file.** A locked store book cannot be opened by
   any of these tools, and that is by design — the honest background is in
   our [DRM explainer](/blog/ebook-drm-explained). Your own manuscripts,
   public-domain books and plain-EPUB purchases all work.
2. **Fix the metadata first.** The converters copy the EPUB's title and
   author into the audiobook's tags — epub_to_audiobook even derives chapter
   names from each chapter's `title` tag. A book that calls itself
   `final-draft-v7 (2)` will be an audiobook called that too. Two minutes in
   a [metadata editor](/epub-metadata-editor) before conversion saves
   re-tagging audio files after.
3. **Run the conversion** with the tool of your choice, locally if the book
   or your privacy matters to you.
4. **Listen to the first five minutes** before committing to the whole book.
   That is where the front matter, the heading narration and the chapter
   boundaries all reveal themselves, while fixing them is still cheap.

## What no tool on this page gives you

A reading, not a performance. A narrator decides that a line is sarcastic, a
model decides only how it is pronounced. Nothing here does character voices,
and names and invented words will sometimes come out wrong with no way to
teach the voice otherwise short of editing the text.

It is also worth knowing that the EPUB format itself has a feature that
solves this from the *other* direction. [Media
Overlays](https://github.com/w3c/epub-specs/blob/main/epub33/core/index.html)
let a publisher ship an EPUB with "pre-recorded audio narration" synchronised
to the text — the spec describes "a read-aloud experience where reading
systems highlight the text as it is narrated". That is a human performance
attached at publishing time, mostly found in children's books and accessible
editions. TTS conversion is the budget mirror image: synthetic, but available
for any book you can open.

And our own tools stop exactly where we said they do. The
[EPUB to TXT converter](/epub-to-txt) extracts a clean, spine-ordered text
file in your browser — nothing uploaded, nothing retained — and that flat
file is the right input when your plan is to paste text into a voice tool in
chunks. But it is deliberately flat: headings come out as plain uppercase
lines, images are dropped rather than described, and the chapter boundaries
survive only as blank lines. For a whole novel with proper chapter markers,
the dedicated converters that read the EPUB's structure directly are the
better instrument, and we would rather tell you that than pretend otherwise.
If the first step you need is just the text, though — it is one drag and
drop away.
