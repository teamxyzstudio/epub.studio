---
title: 'EPUB image captions: why they drift away from their pictures'
excerpt: 'EPUB image captions drift to the next page, lose their styling, or outlive their pictures. Where the glue fails, measured in real paged renders.'
category: 'Typesetting'
ogImage: '/blog-og/epub-image-captions.png'
date: 2026-12-15
author:
  name: 'Mofid Ansari'
  initial: 'M'
tools:
  - docx-to-epub
  - html-to-epub
  - epub-validator
howToTitle: 'How to keep an EPUB caption with its image'
howTo:
  - t: 'Wrap the image and its caption in one figure'
    d: 'In the chapter file, put the img and the caption text inside a single figure element, with the caption in a figcaption. Adjacent paragraphs are not a unit; a figure is.'
  - t: 'Tell the stylesheet the figure is unbreakable'
    d: 'Add figure{page-break-inside:avoid;break-inside:avoid} to the book''s CSS. Without it, the gap between image and caption is a legal place to end a page.'
  - t: 'Re-zip and validate'
    d: 'Repack the EPUB and run it through a validator. In our test the repaired book grew by 40 bytes and passed with no complaints.'
faqs:
  - q: 'Why does my caption show up on the page after its image?'
    a: 'Because the point between an image and the text below it is a legal place for a reading system to end a page, and a tall image often fills the page almost exactly. Unless the book''s CSS marks the figure as unbreakable, the paginator is allowed to strand the caption — and in our paged test render it did: the image ended eleven pixels short of the page edge and the caption moved on alone.'
  - q: 'Does EPUB have a dedicated caption feature?'
    a: 'No. EPUB chapters are HTML, and HTML''s whole caption mechanism is the figcaption element sitting inside a figure element. There is no package-level caption metadata and no caption field in the standard. If the markup does not express the pairing, the format holds no other record that the caption and the image belong together.'
  - q: 'Will captions made in Word survive conversion to EPUB?'
    a: 'The text survives; the caption-ness usually does not. Word records a caption as a paragraph with the Caption style, and converters that do not map that style emit it as an ordinary paragraph. In our test the converted book carried the image and the caption as two unrelated elements, and nothing marked them as a pair.'
  - q: 'Why did my captions stop looking like captions after conversion?'
    a: 'Converters commonly strip class attributes and style information while sanitising HTML, and caption styling usually hangs off exactly those. Our own HTML converter keeps the figure and figcaption tags but removes the classes, so the caption survives structurally while the smaller italic look it had is gone.'
  - q: 'Can an EPUB validator catch a caption separated from its image?'
    a: 'No. Validation checks the container and the declared structure, and a book that strands every caption at a page break is structurally correct. We ran the split-prone test book through a validator and it passed cleanly — where a caption lands is a rendering outcome, decided at read time, not a fault recorded in the file.'
draft: false
---

Print never had this problem. A caption was pasted under its photograph on the board, the two went to the printer as one object, and no force on earth could move them apart. In an ebook the pairing is looser than most people suspect, and it shows: EPUB image captions landing on the page after their picture, captions that stopped looking like captions after a conversion, captions describing an image that is no longer in the book at all.

The complaints recur for years in Adobe's InDesign community — captions splitting from images on EPUB export, captions appearing above the picture, no export setting that keeps the pair together — and on MobileRead and CreativePro, where the standing advice is to wrap both in a `figure` element and hope. The advice is right, as far as it goes. This post measures where it stops going: what actually holds an EPUB image caption to its image, and the three distinct ways that grip fails.

## A caption is only markup standing nearby

EPUB has no caption feature. A chapter is HTML, and HTML's entire mechanism for captioning is one element pair: the [figure element](https://github.com/whatwg/html/blob/main/source) "represents some flow content, optionally with a caption, that is self-contained (like a complete sentence) and is typically referenced as a single unit from the main flow of the document" — and the first `figcaption` child "represents the caption of the figure element's contents. If there is no child figcaption element, then there is no caption."

Read that last sentence literally, because reading systems do. A paragraph of small italic text under an image is not a caption to any machine. It is a paragraph. The pairing exists only when the markup says `<figure><img/><figcaption>…</figcaption></figure>`, and everything downstream — screen readers announcing the caption with the image, stylesheets keeping the two together, converters knowing what travels with what — hangs off that one structural fact.

Which means there are exactly three places for the pairing to fail: it never gets written, it gets written and then stripped, or it gets written, survives, and the paginator is allowed to ignore it anyway.

## The caption that was never attached

Most books are born in a word processor, and a word processor caption is a styled paragraph. Word's Insert Caption produces a paragraph in the Caption style directly below the image — visually a caption, structurally just prose with a costume on.

We built a small `.docx` this run — a body paragraph, an embedded 480 × 320 test plate, a genuine Caption-styled paragraph reading "Figure 1. The test plate…", a closing paragraph — and dropped it on our own DOCX to EPUB converter. The 2,655-byte document became a 3,357-byte EPUB, and the chapter file inside is honest about what happened:

```html
<p><img alt="A blue test plate with a white grid
     and a centred rectangle" src="image-001.png" /></p>
<p>Figure 1. The test plate, 480 x 320 pixels,
   photographed on the bench.</p>
```

The image came through byte-identical — `image-001.png`, 2,662 bytes, exactly the file we embedded. The caption came through as a plain `<p>`. No `figure`, no `figcaption`, no record that these two elements have anything to do with each other. The conversion library we use maps Word's heading styles but has no mapping for Caption, so the style is simply dropped — and with it, the caption-ness. That is not unusual; it is what any converter does when a paragraph style it has no mapping for arrives, and the reason so many converted books carry captions that are captions only to a human eye.

<figure>
<img src="/blog-media/epub-image-captions/docx-to-epub-captions.png" alt="The epub.studio DOCX to EPUB done panel: a pink tick above 'Your EPUB is ready', the line 'captions.epub · 3 KB · never left your device', a 'Style it before downloading' button and a 'Download without styling' button." loading="lazy" />
<figcaption>The live /docx-to-epub run on captions.docx. The EPUB is real and valid — but inside it, the Word caption is an ordinary paragraph.</figcaption>
</figure>

## The page break that lands between them

Suppose the markup is right. The caption can still end up alone, because the seam between an image and the text after it is a perfectly legal place for a paginator to end a page — and a tall image makes that seam land exactly where it hurts.

We built a test book around a 480 × 620 portrait plate and paginated it in Chromium 158 at 320 × 480 pixels a page, filling each page fully before breaking. The image's bottom edge came to rest at 469 of the page's 480 pixels. The caption needed 36. It went to the top of the next page, alone, followed by the resuming body text — the exact symptom from the forum threads, reproduced to the pixel:

<figure>
<img src="/blog-media/epub-image-captions/caption-split-pages.png" alt="Three 320 by 480 paged renders side by side. First panel, labelled 'no keep rule — page 2': a blue gridded test plate fills the page below two lines of prose, with no caption. Second panel, 'page 3: the caption, stranded': the line 'Figure 1. The test plate, 480 × 620 pixels, photographed on the bench.' sits alone at the top above resuming prose. Third panel, 'break-inside:avoid — the figure moves as one': the same plate with its caption directly beneath it." loading="lazy" />
<figcaption>The same book, paged at 320 × 480 in Chromium 158. Without a keep rule the image ends 11 px short of the page edge and the 36 px caption is pushed over the break. With break-inside:avoid on the figure, image and caption travel together.</figcaption>
</figure>

One CSS line changes the outcome. With `break-inside:avoid` on the figure, the paginator treats image-plus-caption as a unit and moves the whole figure to the next page: image across the top, caption directly beneath it. The cost is visible in the panel — the previous page now runs short, ending after its last full paragraph. That trade is inherent. A keep rule does not make space; it chooses which page gets the gap.

Real reading systems know all this, and the one we can read the source of plans for it explicitly. Readium's [CSS safeguards](https://github.com/readium/readium-css/blob/master/css/src/modules/ReadiumCSS-safeguards.css) cap every image at 95% of the viewport height, with the comment "Please consider figures might have a figcaption, which is why 95vh in the first place" — five per cent of the screen held in reserve so a caption has a chance of fitting under its picture. The same file puts `break-inside: avoid` on `img` itself, which keeps the image whole but attaches nothing to it. The reserve is a courtesy, not a guarantee, and a book that wants its captions anchored still has to say so in its own stylesheet. Ours, for the record, doesn't: the stylesheet our converters write centres figures and stops there — no figcaption rule, no keep rule. A book we convert can strand a caption like anyone else's.

## Conversion keeps the words and shreds the rest

The third failure is quieter. We wrote a small HTML file with the markup done properly — `figure`, `figcaption class="caption"`, a stylesheet making the caption small, grey and italic — and ran it through our own <a href="/html-to-epub">HTML to EPUB converter</a>. The structural pairing survived: the 3,217-byte EPUB's chapter still reads `<figure><img …/><figcaption>…</figcaption></figure>`. Two other things did not. The sanitiser strips `class` attributes and drops `style` blocks, so the caption's costume is gone — it now renders at body size in the house style. And the image itself was never packed: the archive contains no `plate.png` at all, just a `src` pointing at nothing. The caption survived its own picture.

Going the other way is worse. The split-prone test book through our EPUB to DOCX converter produced an 8,833-byte Word file with no media parts whatsoever — the exporter drops images — while "Figure 1. The test plate, 480 × 620 pixels, photographed on the bench." sits in the output as an ordinary justified paragraph between two prose paragraphs. Nothing marks where the picture stood. A reader of that document meets a figure number for a figure that does not exist, with no hint that anything is missing. If the images are the point, pull them out of the archive directly — an EPUB is a zip and the pictures are ordinary files inside it — rather than trusting a text-first exporter to carry them.

The description layer has the same fragility for the same reason: alt text is also just an attribute riding on markup, and <a href="/blog/epub-alt-text">alt text in EPUB</a> gets dropped or orphaned along similar seams. Caption and description are two different passengers on the same vehicle.

## Anchoring them, and what it costs

The repair is small enough to do by hand on a finished book. We took the converted EPUB from the Word test — image in one paragraph, caption in the next — wrapped the two in a `figure` with the caption as a real `figcaption`, and added one line to the stylesheet:

```css
figure{page-break-inside:avoid;break-inside:avoid}
```

The book grew from 3,357 to 3,397 bytes and passed our <a href="/epub-validator">EPUB validator</a> with no complaints — which cuts both ways, and is worth being plain about:

<figure>
<img src="/blog-media/epub-image-captions/validator-captions-fixed.png" alt="The epub.studio validator report: a pink tick above the heading 'This EPUB is valid' and one OK line reading 'No problems found. This EPUB is structurally valid.'" loading="lazy" />
<figcaption>The repaired captions-fixed.epub through the live validator. The unrepaired, split-prone original passes identically — caption placement is not a structural property.</figcaption>
</figure>

The split-prone original passes the same check, because where a caption falls is a rendering outcome, not a structural fault — the same boundary that keeps <a href="/blog/epub-widows-and-orphans">widows and orphans</a> outside any validator's jurisdiction. And the keep rule has honest limits. If a figure is taller than the page — image plus caption simply cannot fit together anywhere — the avoidance is unsatisfiable and paginators ignore it, rightly. We also can't tell you how every Kindle, Kobo or Apple Books build fragments a figure; nothing here substitutes for opening the book on the device that matters to you. What the rule does is narrow the failure to the genuinely impossible cases, instead of the merely unlucky ones.

If the book starts in Word, the practical route is the one this post walked: convert with our <a href="/docx-to-epub">DOCX to EPUB tool</a>, then spend the two minutes wrapping the captioned images into real figures. The converter gets the pictures in losslessly; the figure markup is the part only you know belongs together.
