---
title: 'EPUB image formats: what works and what breaks'
excerpt: 'EPUB allows five image formats: JPEG, PNG, GIF, SVG and WebP. We built one book carrying all five and tested what renders, converts and breaks.'
category: 'Formats explained'
ogImage: '/blog-og/epub-image-formats.png'
date: 2026-12-04
author:
  name: 'Mofid Ansari'
  initial: 'M'
tools:
  - epub-compressor
  - epub-to-pdf
  - epub-validator
faqs:
  - q: 'Does EPUB support WebP images?'
    a: 'Yes, on paper. WebP is one of the five core image media types in EPUB 3.3, so a conforming reading system has to accept it. In practice support lags the spec: software readers that ride on a modern browser engine render WebP fine, while older e-ink firmware built before the format entered the spec may show nothing where the picture should be. JPEG and PNG remain the only choices that work everywhere.'
  - q: 'Which is better for ebook photographs, JPEG or PNG?'
    a: 'JPEG, almost always. When we encoded the same photographic scene both ways at the same pixel size, the JPEG came out at 16,936 bytes and the PNG at 238,367 — fourteen times larger for no visible benefit on that kind of image. PNG earns its bytes only where its losslessness matters: line art, screenshots, text in images, or anything that needs transparency.'
  - q: 'Can I rename a WebP file to .jpg so older readers accept it?'
    a: 'No. Renaming changes neither the bytes nor the problem: a reader that cannot decode WebP still cannot decode it under a different name. It also makes things worse for conversion tools, many of which decide how to handle an image from its extension or declared media type rather than sniffing the bytes. If you need compatibility, actually re-encode the image to JPEG or PNG.'
  - q: 'Why did some images disappear when I converted my EPUB to PDF?'
    a: 'Most likely they are in a format the converter does not embed. Our own EPUB to PDF tool is a live example: fed a book carrying all five formats, it kept the JPEG, PNG and GIF pages but silently dropped the WebP and SVG images while keeping their captions. Other converters have their own gaps. Re-encoding offending images to JPEG or PNG before converting is the reliable route.'
  - q: 'Can I use HEIC photos from an iPhone in an EPUB?'
    a: 'Not directly. HEIC — like AVIF — is not in the EPUB core media types table, which makes it a foreign resource: the spec only allows it if you also provide a fallback in a core format, and most reading systems will not decode it anyway. Export or convert the photo to JPEG first; every tool in the chain understands that.'
---

Put a photograph in an ebook and you have quietly made a format decision —
and the advice online about epub image formats has not kept up with the
spec. The question keeps resurfacing on MobileRead and in Calibre's bug
tracker in two shapes: the old one, *JPG or PNG?*, and the new one, *why do
the WebP images in this book show up as blank boxes on my ereader?*

The specification's answer is short. The current [EPUB 3.3 core media
types](https://www.w3.org/TR/epub-33/#sec-core-media-types) table lists
exactly five image formats a reading system must accept: **GIF, JPEG, PNG,
SVG and WebP**. Anything else — HEIC, AVIF, TIFF, BMP — is a "foreign
resource" that needs a declared fallback and still may not render.

The real answer is longer, because *must accept* and *will display* are
different things. So we built one small book that carries the same scene in
all five formats, and ran it through a browser engine, a validator and two
converters. Here is what actually happened.

## The five formats the spec allows

| Format | Manifest media-type | Standing |
|---|---|---|
| JPEG | `image/jpeg` | Core since EPUB's beginning; the photograph default |
| PNG | `image/png` | Core; lossless, supports transparency |
| GIF | `image/gif` | Core; legacy palette format, 256 colours |
| SVG | `image/svg+xml` | Core; vector, doubles as a content document |
| WebP | `image/webp` | Core **as of EPUB 3.3** — the spec's own change log dates the addition to November 2020, during 3.3's drafting |

That last row is where the trouble lives. Every EPUB 2 and EPUB 3.2 book in
existence got by on the first four; WebP arrived with 3.3, which means every
reader built or last updated before then has never heard of it. The spec
itself is candid about the gap — its words, not ours:

> Being a core media type resource does not mean that reading systems will
> always render the resource, as not all reading systems support all
> features of EPUB 3.

## One scene, five files, one book

We drew a test scene — gradient sky, sun, hills, a layer of noise so the
encoders had real work to do — and had a browser engine encode it as JPEG,
PNG and WebP at the same 480 × 320 pixels. The sizes are the whole
photograph argument in three numbers:

- **JPEG (quality 0.8): 16,936 bytes**
- **WebP (quality 0.8): 12,412 bytes**
- **PNG (lossless): 238,367 bytes**

Fourteen times heavier for the PNG, on photographic content, with no visible
difference at reading size. The same ratio is why a photo-heavy EPUB built
from PNGs balloons. The other two formats joined by different routes: the
SVG is the same scene redrawn as 455 bytes of vector markup, and the GIF is
a small flat-colour plate we encoded by hand — browsers cannot write GIFs,
and flat graphics are the only job the format still does well.

All five went into `gallery.epub`, one image per chapter, each declared with
its correct media-type in the manifest. The whole book is 268,198 bytes, and
the PNG alone is 89% of it.

![Five versions of the test scene rendered side by side in Chromium: the JPEG, PNG, SVG and WebP sunset scenes all display identically, and the GIF — a small hand-built book icon in four flat colours — renders beside them.](/blog-media/epub-image-formats/render-grid.png)

In a browser engine, the whole question dissolves: our layout probes
reported every one of the five decoded at its full natural size, WebP
included. Any reading app that rides on a modern browser engine — which includes our
own converters, and most desktop and phone apps — handles all five without
comment. The format problem is not a format
problem. It is a *fleet* problem: the oldest device your book will ever meet
sets the rules.

## Core does not mean rendered

Vendor documentation and owner reports tell the same split story. Kobo's
[developer guidelines](https://github.com/kobolabs/epub-spec#supported-image-formats)
state that its platforms "support the core image types outlined in the W3C
spec", WebP included, and recommend PNG "where image quality must be
preserved". Yet reader reports of WebP pages coming up empty on older Kobo
hardware keep appearing on MobileRead — threads as recent as this summer —
because a 2014-era firmware cannot decode a format standardised years after
it shipped. Calibre's bug tracker carries the same history from the tool
side: WebP handling arrived piecemeal, viewer first, converters later.

We cannot test e-ink firmware from here, so we will not pretend to rank
devices. The structural fact is enough: WebP is legal EPUB, and a legal EPUB
can still meet a reader that was finished before the law changed.

## The conversion test: three survive, two vanish

Converters are where format choices stop being cosmetic, so we fed
`gallery.epub` to our own [EPUB to PDF converter](/epub-to-pdf) and then
read the produced PDF object by object. The result is the clearest format
support matrix we can offer, because it is our own:

![The EPUB to PDF tool's finished state: 'Your PDF is ready — gallery.pdf · 202 KB · never left your device' with a Download PDF button.](/blog-media/epub-image-formats/epub-to-pdf-gallery.png)

The PDF came out at 206,573 bytes with six pages — and exactly four embedded
image objects:

- the **JPEG passed through byte-identical**: a 480 × 320 `DCTDecode` object
  of exactly 16,936 bytes, the input file's size to the byte;
- the **PNG stayed lossless**: a Flate-compressed RGB object plus a
  grayscale soft-mask carrying its alpha channel;
- the **GIF was rasterised**: it arrived as a 64 × 64 JPEG of 3,300 bytes,
  re-encoded in transit;
- the **WebP and SVG pages kept their headings and captions — and lost
  their pictures.** No image object, no error, nothing. The PDF engine
  underneath cannot embed either format, so the converter skips them
  silently.

That last behaviour is a limitation of our own tool and this post is us
saying so. It is also exactly the class of surprise the format question is
really about: every converter in the wild has such a matrix, almost none of
them publish it, and the symptom — [images missing after a
conversion](/blog/epub-images-not-showing) — rarely names the format as the
cause.

## What a validator does and does not catch

`gallery.epub`, WebP and all, sails through our [validator](/epub-validator)
— which is correct, since the book is structurally valid EPUB 3.3:

![The EPUB validator reporting 'This EPUB is valid — no problems found. This EPUB is structurally valid.' on gallery.epub, the five-format test book.](/blog-media/epub-image-formats/validator-gallery.png)

But know what a pass covers. Ours checks the container: the mimetype file,
`container.xml`, the package document, required metadata, and that every
manifest entry resolves to a real file. It does not decode images, and it
does not cross-check a manifest's declared media-type against the actual
bytes — a book declaring `image/jpg` (a typo for `image/jpeg` that full
EPUBCheck flags) or carrying JPEG bytes under a `.png` name passes here.
Validation tells you the book is built right, not that every reader will
paint every picture.

That mismatch case is less hypothetical than it sounds. Running
`gallery.epub` through our compressor shrank it from
268,198 to 42,990 bytes — "2 of 2 images shrunk, 223 KB saved" — by
re-encoding the oversized photographic PNG as JPEG data. The honest edge:
it writes those JPEG bytes back under the original `picture.png` name with
the manifest still saying `image/png`. Every renderer we can test sniffs
the real bytes and displays it anyway, but it is a declared-versus-actual
mismatch, and we are noting it here and in our own tracker rather than
hiding it. The GIF, SVG and WebP entries came through untouched — the
compressor only re-encodes JPEG and PNG.

## Picking a format in practice

The boring advice survives all of the above testing intact. **Photographs:
JPEG.** The 14× size gap against PNG is the arithmetic, and quality loss at
sane settings is invisible at reading size — if your images are already
[blurry after a conversion](/blog/epub-images-blurry), that damage happened
elsewhere. **Line art, screenshots, transparency: PNG**, which is also
Kobo's own recommendation where quality must hold. **Diagrams you want
sharp at every size: SVG**, accepting that some pipelines — ours included —
treat it as decoration they may drop. **GIF: only for flat legacy graphics**
you already have. **WebP: a real saving (27% under our JPEG at the same
quality setting) that you should spend only when you know the book stays on
modern software readers** — a web-first comic, a book for a browser-based
class reader — and never on a book headed for unknown e-ink hardware.

And if the practical problem in front of you is the common one — a
photo-heavy EPUB that outgrew a store's size limit because its images are
all PNG — you do not need to rebuild the book by hand. Drop it on our
[EPUB compressor](/epub-compressor) and it will re-encode the oversized
rasters to JPEG in place; our five-format test book came out 84% smaller.
The pictures stay on the page. The bytes stop pretending to be a format
they never needed.
