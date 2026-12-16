---
title: 'Ebook cover stretched: why some screens distort it'
excerpt: 'An ebook cover stretched on one screen and fine on another is not a damaged image. A one-line SVG wrapper sets the shape — and one attribute fixes it.'
category: 'Fix it'
ogImage: '/blog-og/ebook-cover-stretched.png'
date: 2026-12-16
author:
  name: 'Shahid Ansari'
  initial: 'S'
tools:
  - epub-cover-editor
  - epub-validator
  - epub-to-pdf
howToTitle: 'How to fix a stretched EPUB cover'
howTo:
  - t: 'Look inside the book for the wrapper'
    d: 'Rename the .epub to .zip, extract it, and open titlepage.xhtml (or whatever file the spine lists first). If the cover sits inside an svg element, read its preserveAspectRatio value.'
  - t: 'Change none to xMidYMid meet'
    d: 'Edit that one attribute, save, and zip the folder back up with the mimetype file first and uncompressed. The image itself stays untouched.'
  - t: 'Validate the edited book'
    d: 'Drop the result on an EPUB validator. Both versions of our test book came back with no problems found.'
faqs:
  - q: 'Why does the cover look right in one app and stretched in another?'
    a: 'Because the wrapper scales the cover to whatever viewport it is given, and every app and device hands it a different one. Our square test cover rendered at a 0.75 width-to-height ratio in a portrait window and 1.333 in a landscape one, from the same file. An app whose pane happens to match the image''s own ratio shows no distortion at all, which is why the problem seems to come and go.'
  - q: 'Is the image file inside the EPUB damaged?'
    a: 'No. The stretch happens at render time, not in the file. When we unzipped our test book, the cover PNG was byte-for-byte the image we put in; the distortion came entirely from the SVG element scaling it to the screen. That is also why the same book can look perfect on one device and wrong on another.'
  - q: 'Does preserveAspectRatio="none" ever make sense on a cover?'
    a: 'It is a deliberate trade, not a bug. With none, the cover fills the screen edge to edge with no white bands, and on a screen close to the image''s own proportions the distortion is too small to notice. The further your screen''s shape drifts from the cover''s, the worse the trade gets.'
  - q: 'Will converting the book again fix the stretch?'
    a: 'It can. Calibre''s EPUB output has a preserve cover aspect ratio option, and its cover code shows exactly what it does: enabled, the wrapper is written with xMidYMid meet instead of none. You get letterboxing bands instead of distortion. Re-converting without that option rewrites the same stretching wrapper again.'
  - q: 'What shape should a replacement cover be?'
    a: 'Taller than wide. Most reading screens and shelf thumbnails are portrait, so a cover around 1:1.5 to 1:1.6 keeps both the bands and the stretch small whatever the wrapper says. The shape matters more than the pixel count for this particular problem — a perfectly sized square image will still distort inside a stretching wrapper.'
draft: false
---

The complaint has a distinctive shape: the cover looks fine on the laptop,
stretched on the ereader. Or fine inside the book, squashed on the sleep
screen. Or — the maddening one — you replace the image with a freshly resized
version and the book shows the new picture with exactly the same distortion.
Threads about an ebook cover stretched this way have been accumulating on
MobileRead since at least 2010, most of them orbiting one Calibre checkbox
called "Preserve cover aspect ratio".

The image is almost never the problem. In most converted EPUBs the cover is
wrapped in a page of SVG, and one attribute on that wrapper decides whether
your picture keeps its proportions or is pulled to the exact shape of whatever
screen it lands on. The attribute travels with the book. The screen changes
every time you open it somewhere new. That combination is the whole mystery.

## One book, two different distortions

To pin this down we built a deliberately square 800×800 test cover — a circle
over a ruled grid, because a circle cannot hide being stretched — and packed it
into a hand-built EPUB whose cover page is the standard SVG wrapper with
`preserveAspectRatio="none"`. Then we opened that page in Chromium at two
window shapes and measured the rendered image box.

In a 360×480 portrait window, the square image rendered at 360×480 — a
width-to-height ratio of 0.75, and the circle became a tall ellipse. In a
480×360 landscape window, the same book rendered the same image at 1.333 — a
wide ellipse. One file, two opposite distortions, and neither matches the
square picture actually stored in the archive.

A second book, identical except that its wrapper says
`preserveAspectRatio="xMidYMid meet"`, rendered the image at 360×360 in both
windows. Ratio 1.0, circle still a circle, with blank bands filling the space
the image declined to stretch into.

<figure>
<img src="/blog-media/ebook-cover-stretched/stretch-vs-meet.png" alt="Two 360 by 480 renders side by side. Left, labelled preserveAspectRatio none: a square test cover with a ruled grid and the text SQUARE 800×800, pulled to fill the full portrait page so its circle is a tall ellipse. Right, labelled preserveAspectRatio xMidYMid meet: the same cover drawn square at 360 by 360 with white bands above and below, the circle still round." width="1424" loading="lazy" />
<figcaption>The same square cover in two otherwise-identical EPUBs, rendered in Chromium at 360×480. Only the wrapper's preserveAspectRatio value differs.</figcaption>
</figure>

## The wrapper that decides the shape

Open almost any Calibre-converted EPUB and the first spine item is a
`titlepage.xhtml` that contains no prose at all — just an `<svg>` element
with your cover inside it. The template comes from Calibre's
[CoverManager source](https://github.com/kovidgoyal/calibre/blob/master/src/calibre/ebooks/oeb/transforms/cover.py):
an SVG sized `width="100%" height="100%"`, a `viewBox` taken from the cover
image's own pixel dimensions (with `600, 800` kept as the fallback when the
dimensions cannot be read), and a `preserveAspectRatio` filled in from one
line of code:

```python
ar = 'xMidYMid meet' if preserve_aspect_ratio else 'none'
```

The `preserve_aspect_ratio` flag defaults to `False` in that class. Off means
`none`, and `none` has a precise meaning. The
[SVG specification](https://github.com/w3c/svgwg/blob/master/master/coords.html)
defines it as: "Do not force uniform scaling. Scale the graphic content of the
given element non-uniformly if necessary such that the element's bounding box
exactly matches the SVG viewport rectangle."

Exactly matches the viewport rectangle. The viewport is your screen, or the
reading pane, or the sleep-screen buffer — whatever is drawing the page at
that moment. So the cover's final shape is not stored anywhere in the book.
It is computed, at render time, from a screen the book has never seen. That
is why the stretch follows the device and not the file.

`xMidYMid meet` is the other branch of the same line: force uniform scaling,
centre the image, and let the leftover space go empty. Those are the bands
people call letterboxing. The spec makes them the default for SVG generally —
it is the cover wrapper that opts out.

## Why swapping the image changes nothing

The natural response to a stretched cover is to fix the image: re-crop it,
resize it, export it again, replace it. We did this live, with our own
cover editor — dropped the stretching test book on it,
chose a new 1000×1000 image in a different colourway, and downloaded the
result.

The tool did its job precisely. The book grew from 51,791 to 62,804 bytes;
unzipping both and comparing entry by entry, `cover.png` now held the new
image byte-for-byte, and `titlepage.xhtml` was byte-identical to the original
— all 831 bytes of it, `preserveAspectRatio="none"` included. Our editor
replaces the registered cover image and updates the manifest; it does not
parse spine pages looking for SVG wrappers to rewrite. Re-rendered in the same 360×480 window, the new image drew at
360×480. Ratio 0.75 again.

<figure>
<img src="/blog-media/ebook-cover-stretched/swap-still-stretched.png" alt="Two 360 by 480 renders side by side. Left: the original light square cover stretched to fill the portrait page, its circle an ellipse. Right: a new dark 1000 by 1000 cover with the text NEW 1000×1000, swapped in by the cover editor, equally stretched to the full page with an elliptical circle." width="1424" loading="lazy" />
<figcaption>Before and after the live /epub-cover-editor run. The image changed; the untouched wrapper stretched the new one the same way.</figcaption>
</figure>

<figure>
<img src="/blog-media/ebook-cover-stretched/cover-editor-replace.png" alt="The epub.studio cover editor's finished state: a pink tick above 'Your updated EPUB is ready', the line 'stretchbook.epub · 61 KB · never left your device', and a Download EPUB button." width="760" loading="lazy" />
<figcaption>The live replace run that produced the right-hand render: stretchbook.epub, 61 KB, new cover registered.</figcaption>
</figure>

This is the trap in every "I replaced the cover and it is still stretched"
thread. The geometry never lived in the image. If you are adding a cover to a
book that lacks one, the [add-a-cover workflow](/blog/add-cover-to-epub) works
exactly as expected — because a flag gets written, not a wrapper. It is only
the books that already carry a stretching titlepage where image surgery
cannot help.

## The one-attribute fix

Since the shape is one attribute, the repair is one attribute. Rename the
`.epub` to `.zip` and extract it. Open the first file in the spine — usually
`titlepage.xhtml`, and Calibre's version marks itself with
`<meta name="calibre:cover" content="true"/>`. Find
`preserveAspectRatio="none"` on the `<svg>` element and change it to
`preserveAspectRatio="xMidYMid meet"`. Zip the folder back up, `mimetype`
first and uncompressed, and rename it to `.epub`.

Our two test books are exactly this edit applied to one another, and the
measurements above are the before and after: 0.75 and 1.333 became 1.0 on
both screen shapes. Both books also pass [our validator](/epub-validator)
with "No problems found" — checked live on each — so nothing about the edit
threatens the file's structural validity.

If hand-editing a zip is not your idea of an afternoon, the same fix is
available at conversion time: Calibre's EPUB output options include the
"Preserve cover aspect ratio" switch those MobileRead threads keep
rediscovering, which simply makes its template take the `xMidYMid meet`
branch. Re-convert with it enabled and the new book's wrapper letterboxes
instead of stretching.

## Covers with no wrapper at all

There is a third shape of cover, and it is the one our own converters write:
no cover page whatsoever. A book from our text or comic-archive converters
carries its cover as a manifest entry flagged
`properties="cover-image"` and nothing else — no titlepage, no SVG, no
geometry instruction of any kind. What a reading app does with that flag is
entirely its own decision: most synthesise a shelf thumbnail and a first page
themselves, each with its own fit policy. The same synthesis is why
[a cover can render twice](/blog/epub-cover-shows-twice) when a flag and a
titlepage disagree.

| Cover shape | What the file says | What you see |
|---|---|---|
| SVG wrapper, `preserveAspectRatio="none"` | match the screen exactly | fills the screen; distorts whenever screen and image shapes differ |
| SVG wrapper, `xMidYMid meet` | scale uniformly, centre | correct proportions, blank bands on mismatched screens |
| Flag only (`properties="cover-image"`) | here is the cover; no geometry stated | whatever the reader's own cover rendering decides |

None of the three is wrong. They are three different answers to the question
"who decides the shape?" — the file emphatically, the file politely, or the
reader alone.

## What this fix will not do

Being realistic about the edges. If the pixels themselves were distorted
before they went into the book — a square logo pasted onto a 600×800 canvas,
a cover exported at the wrong size with "stretch to fit" — no attribute will
recover them, because the damage is baked into the image. That is a different
fault from this one, the way [a blurry cover](/blog/epub-images-blurry) is:
re-export the artwork and replace it, and this time the replacement will
actually take.

Shelf thumbnails are also outside the wrapper's reach. The grid of covers in
a reading app's library is drawn by the app from the flagged image, not from
the titlepage, so a stretched library tile can survive a perfectly repaired
book. The file simply has no say there.

And one honest limitation of ours: convert the stretching test book with our
EPUB to PDF tool and the cover vanishes entirely. The 51,791-byte book became
a 3,633-byte, two-page PDF containing zero images — page one holds just the
word "Cover", the SVG element's accessibility title. Our PDF converter's
block extractor handles `<img>` tags but has no branch for SVG `<image>`
elements, so a wrapped cover survives only as its text alternative. The body
pages, which is to say everything that is not the wrapper, come through —
and when the converter does place an image, it scales width and height by
the same factor, so nothing we write ever stretches one.

The distortion itself, though, is the cheapest fix in this corpus: one
attribute, no image editing, no re-conversion required. And if the cover
genuinely does need a better image while you are in there, the
[EPUB cover editor](/epub-cover-editor) will swap it in place without
touching anything else in the archive — we measured exactly how little else
it touches.
