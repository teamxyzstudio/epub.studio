---
title: 'Audio and video in EPUB: what plays, what goes silent'
excerpt: 'Audio and video in EPUB: which formats the spec guarantees, why no video codec is promised, and what happens to embedded players in conversion.'
category: 'Formats explained'
ogImage: '/blog-og/audio-and-video-in-epub.png'
date: 2026-12-08
author:
  name: 'Shahid Ansari'
  initial: 'S'
tools:
  - epub-validator
  - epub-to-pdf
  - html-to-epub
faqs:
  - q: 'Can an EPUB file contain video?'
    a: 'Yes — the format allows the HTML video element inside chapters, and the file travels in the archive like any other resource. What no EPUB version promises is a video format every app must play: the specification names no required codec, it only encourages reading systems to support H.264 or VP8. Whether your clip actually plays is decided by each reading app, not by the file.'
  - q: 'Why does my embedded audio play in one app and not another?'
    a: 'Because support is per-platform, not per-format. MP3 and AAC are core media types, so a conforming reading system is expected to handle the file — but vendors scope that promise to specific platforms. Kobo''s own developer documentation, for example, supports embedded audio on its iOS and Android apps and not on its e-ink readers or desktop app. The same book is silent on one shelf and fine on another.'
  - q: 'Why did my YouTube embed disappear from my EPUB?'
    a: 'A web embed is an iframe, and iframes are exactly what EPUB export pipelines remove — our own HTML converter strips them, and the surrounding paragraphs close over the gap. Even where the markup survives, an ereader is often offline, so there is nothing to stream. If the video matters, host it on the web and put an ordinary link in the text instead.'
  - q: 'Does embedded audio or video survive converting an EPUB to PDF?'
    a: 'No. A PDF page is static, so a converter either drops the player or keeps whatever fallback text sat inside it. In our test, a 45 KB book carrying an MP3 and an MP4 became a 4 KB, two-page PDF: both players gone, both fallback sentences printed as ordinary paragraphs where the players used to be.'
  - q: 'Why does a book with broken media links still pass validation?'
    a: 'Structural validation checks the container: that the mimetype is right, the package document parses, and every file the manifest lists is really in the archive. Our validator never parses chapter markup, so an audio element pointing at a file that was never packed is invisible to it. A clean validation report means the book is structurally sound, not that every player in it will play.'
  - q: 'What audio format should I use in an EPUB?'
    a: 'MP3 is the safest choice — it is a core media type, which is the specification''s strongest guarantee of reading-system support. AAC in an MP4 container and OPUS in OGG hold the same status, with OPUS added in EPUB 3.3. Anything else is a foreign resource that needs a fallback, and nothing obliges an app to play it.'
draft: false
---

This one keeps resurfacing on Adobe's InDesign community and on MobileRead:
a book goes out with a sound clip or a short film embedded, the preview on
the author's machine plays it beautifully, and then a reader writes in — the
player is silent, or shows controls that do nothing, or the video simply is
not there any more. Audio and video in EPUB occupy a strange legal position:
the format genuinely supports both, and almost nothing guarantees you will
ever hear them.

The gap between those two statements is where every one of those forum
threads lives. So we built a book that carries real media, pushed it through
a real browser engine and our own tools, and measured where the sound
actually stops.

<div class="callout">
<div class="callout-kicker">The short answer</div>
EPUB 3 allows the HTML <code>audio</code> and <code>video</code> elements inside chapters. Audio has three guaranteed formats — MP3, AAC in MP4, OPUS in OGG. Video has <strong>none</strong>: the spec names no required codec, and each reading app decides what to play, on which of its platforms. Embedded web players (iframes) are stripped by most export pipelines, including ours.
</div>

## What the spec guarantees, and where it stops

EPUB 3.3 sorts every resource a book can carry into tiers. The top tier is
the [core media types](https://github.com/w3c/epub-specs/blob/main/epub33/core/index.html)
— formats a conforming reading system is expected to handle, no fallback
required. For sound, that table has three rows:

| Format | Manifest media type | Status |
| --- | --- | --- |
| MP3 | `audio/mpeg` | Core media type |
| AAC-LC in MP4 | `audio/mp4` | Core media type |
| OPUS in OGG | `audio/ogg; codecs=opus` | Core media type (added in 3.3) |
| Any video codec | `video/*` | Exempt — no guarantee at all |

Video never got a row. The specification is unusually frank about why:
video files are exempt from the fallback rules "because there is no
consensus on a core media type video format at this time (i.e., there is no
format to fallback to)". Reading systems are "encouraged to support at
least one of the H.264 and VP8 video codecs", but the same passage says
support for video codecs "is not a conformance requirement". Twenty years
of container wars, codec royalties and hardware decoding politics,
compressed into one subclause.

The spec also describes, in its own flat prose, exactly the silent failure
those forum threads report. When reading systems support the audio and
video elements but not the media format inside them, "they do not render
the embedded content for the user". No error, no broken icon mandated —
nothing. The book keeps its secret.

## The engine is willing — we measured it

To separate "the format can't do this" from "the app won't do this", we
hand-built mediabook.epub this run: 45,488 bytes, two chapters, correct
manifest. Chapter one carries a two-second 440 Hz sine tone we encoded with
ffmpeg — tone.mp3, 16,553 bytes, declared `audio/mpeg`. Chapter two carries
a two-second H.264 test pattern with an AAC track — clip.mp4, 28,140 bytes,
declared `video/mp4`. Both players use the child-`source`-plus-visible-text
wiring, for reasons that pay off two sections down.

Loaded straight into Chromium 158, both chapters just work. The audio element reported a duration
of 2 seconds and reached readyState 4; after a programmatic play, its
clock stood at 1.120 seconds of the tone 1,200 milliseconds later. The
video element decoded 320×240 pixels and had played 1.116 seconds over the
same stretch. (One harness honesty note: headless Chromium blocks unsolicited
playback, so the probe ran with the browser's autoplay policy relaxed —
which is itself a preview of the next section.)

<figure>
<img src="/blog-media/audio-and-video-in-epub/harness-audio-chapter.png" alt="A rendered EPUB chapter titled 'The sound of one sine wave' with a paragraph explaining the two-second MP3 tone, an audio player showing 0:01 / 0:02 with a progress bar half filled, and a paragraph reading 'Text after the player, so a flattened export shows where the element sat.'" width="960" loading="lazy" />
<figcaption>mediabook.epub, chapter one, rendered by Chromium 158 in our harness: the MP3 player paused mid-tone at 0:01 of 0:02 after a measured playback probe.</figcaption>
</figure>

<figure>
<img src="/blog-media/audio-and-video-in-epub/harness-video-chapter.png" alt="A rendered EPUB chapter titled 'A moving picture' with a paragraph noting no video format is a core media type, and a 320-pixel video player showing a colour-bar test pattern with controls reading 0:00 / 0:02." width="960" loading="lazy" />
<figcaption>Chapter two in the same harness: the H.264 test pattern decoded and shown with controls. The engine has no trouble — what varies is the app around it.</figcaption>
</figure>

That is the point of the experiment: a current browser engine — the kind
of machinery reading apps build their rendering on — handles a correctly
packed MP3 and H.264 MP4 without complaint. When your sound doesn't play,
the limiting factor is almost never the decoder.

## Platforms, not formats, make the call

It is the layer above the engine that says no, and the clearest public
record of that is [Kobo's own EPUB documentation](https://github.com/kobolabs/epub-spec#multimedia-support--media-overlays).
"Embedded audio and video is currently supported on Kobo's iOS and Android
platforms for all content" — which is a precise way of saying: not on the
e-ink readers most people picture when they hear the name, and not in the
desktop app. Their platform matrix spells it out, audio/video a flat N for
Desktop and eInk. The same page disables another author expectation:
autoplay is not supported on any Kobo platform — elements carrying the
attribute "will display but will not begin playback without user
interaction".

Their QA section reads like a summary of the forum threads that prompted
this post: "Kobo often receives content with embedded audio that does not
work on one or both of our iOS and Android platforms", usually because the
media was never tested beyond the one device on the author's desk. One
vendor publishing one honest matrix is the visible part; we have no Kindle,
Apple Books or e-ink hardware in this environment, so we make no claims
about those — which is, of course, the author's whole problem in miniature.
The only answer anyone can stand behind is per-platform testing.

## What export pipelines do to players

A reading app at least gets the chance to say no. A format conversion
doesn't even keep the question. We ran mediabook.epub through our live
[EPUB to PDF converter](/epub-to-pdf): 45,488 bytes in, 4,104 bytes out,
two pages. Every byte of media gone. In its place, the exact sentences we
had written inside the players as fallback text — "The device you are
reading on cannot play audio…" — printed as ordinary paragraphs,
confirmed by decompressing the PDF's content streams. The converter's
shared block extractor has no audio or video branch at all (code-verified
in our `htmlToBlocks`): it recurses into the element, keeps whatever text
it finds, and the player evaporates. The same extractor feeds our TXT and
DOCX exports, so the flattening is identical there.

<figure>
<img src="/blog-media/audio-and-video-in-epub/epub-to-pdf-mediabook.png" alt="The epub.studio EPUB to PDF tool's finished state: a pink check mark above 'Your PDF is ready', the line 'mediabook.pdf · 4 KB · never left your device', and a Download PDF button." width="760" loading="lazy" />
<figcaption>The 45 KB media book leaves the EPUB to PDF tool as a 4 KB document: players flattened into their own fallback sentences.</figcaption>
</figure>

Going the other direction is more instructive, because it reproduces the
most-reported symptom of all — the embed that simply vanishes. We wrote an
821-byte web page carrying three things: an audio element, a video element,
and a YouTube iframe, then fed it to our [HTML to EPUB converter](/html-to-epub).
The output tells three different stories:

- **The iframe is gone.** Not broken — gone, with the paragraphs before and
  after it sitting flush. Our sanitiser removes `script`, `style`, `iframe`,
  `object` and `embed` wholesale, because an EPUB chapter must be
  self-contained XHTML and an ereader is routinely offline. Every serious
  export pipeline makes some version of this cut, which is why "my embedded
  YouTube video disappears" threads end the way they do.
- **The audio and video markup survives.** Both elements arrive intact in
  the chapter, controls and all.
- **The media files do not.** The converter packs chapters and a stylesheet;
  tone.mp3 and clip.mp4 were never copied into the archive, and the
  manifest lists four entries, none of them media. The output renders two
  perfectly styled players wired to files that do not exist.

That last book is the forum symptom in its purest form: nothing visibly
wrong until a reader presses play.

## Why the validator waves it all through

Both books — the correct one and the one with starving players — pass our
live validator with the same report: "No problems
found. This EPUB is structurally valid." That is not a bug in the tool so
much as a boundary worth understanding. Structural validation proves the
container: mimetype, package document, and that every file the manifest
declares is really in the archive. Our implementation never parses chapter
markup (code-verified this run), so a `src` pointing at a ghost is beyond
its sight — and a fully conformant book with perfect media can still sit
silent on a device whose platform said no. Valid and playable are simply
different properties.

<figure>
<img src="/blog-media/audio-and-video-in-epub/validator-field-notes.png" alt="The epub.studio EPUB validator showing a pink check mark, the heading 'This EPUB is valid' and one OK line reading 'No problems found. This EPUB is structurally valid.'" width="760" loading="lazy" />
<figcaption>The book whose players point at files that were never packed: structurally flawless, verified live. Valid and playable are different properties.</figcaption>
</figure>

## Using media without stranding your readers

Being realistic about this: embedded media is the most platform-dependent
feature the format has, and the honest playbook is short.

**Pack and declare it properly.** The file inside the archive, the
manifest row with the right media type, MP3 or AAC for sound. For video,
H.264 in MP4 is the encouraged-but-unpromised default.

**Write the fallback as visible text.** Kobo's documentation recommends
exactly the wiring we used: the media in a child `source` element, and a
human sentence inside the player telling e-ink readers where else to find
the content. It costs one line and is the only part of the player
guaranteed to render everywhere — in our PDF test it was the only part
that survived at all.

**Link out instead of embedding when the platform matters more than the
immersion.** An ordinary hyperlink to hosted video works in every app with
a browser nearby, weighs nothing, and never strands anyone.

**Keep the weight in mind.** Our two-second demo tracks already outweighed
their book's text twenty-fold; real narration at audiobook length balloons
a file the way [oversized images](/blog/epub-image-formats) do, only
faster. And if what you actually want is the whole book as narration
rather than clips inside it, that is a different pipeline — the
[EPUB to audiobook routes](/blog/epub-to-audiobook) — or, for synchronised
read-along narration, the spec's separate Media Overlays machinery, which
is its own project entirely.

After the media is in, the five-minute check that costs nothing: run the
book through the [EPUB validator](/epub-validator) to prove every file you
think you packed is really in the archive and declared — and then press
play on every platform you intend to name on the store page. The first
half is structure, and tools can promise it. The second half is playback,
and nothing in the spec promises it for you.
