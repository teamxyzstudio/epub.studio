---
title: 'Extract images from an EPUB: the pictures are ordinary files'
excerpt: 'Every EPUB is a zip archive, so you can extract images from it with tools you already have. The files come out byte-identical — here is the safe way.'
category: 'How-to'
ogImage: '/blog-og/extract-images-from-epub.png'
date: 2026-12-09
author:
  name: 'Mofid Ansari'
  initial: 'M'
tools:
  - cbz-to-epub
  - epub-to-docx
  - epub-cover-editor
howToTitle: 'How to extract images from an EPUB'
howTo:
  - t: 'Copy the book file'
    d: 'Work on the copy and leave the original alone. Extraction never has to touch the book you actually read.'
  - t: 'Rename the copy to .zip'
    d: 'Change the extension from .epub to .zip. Nothing inside the file changes — the two names describe the same archive.'
  - t: 'Unzip it'
    d: 'Double-click the archive, choose Extract All, or run unzip on the command line. A folder appears with the book''s real contents.'
  - t: 'Collect the images from the content folder'
    d: 'Look inside the folder next to content.opf — often OEBPS or OPS — and sort by file type. Every .jpg, .png, .gif, .svg or .webp there is the original file, ready to copy out.'
faqs:
  - q: 'Do I lose quality when I extract images from an EPUB?'
    a: 'No. Extraction is not a conversion — the zip entry holding each image is decompressed back to exactly the bytes the book carries. In the test in this post, both extracted files compared byte-identical to the originals that went in, which no screenshot or re-export can match.'
  - q: 'Where are the images once I unzip the book?'
    a: 'In the book''s content folder, which sits next to its content.opf package file — OEBPS and OPS are the common names, but the layout varies by publisher. The reliable approach is to list the archive first, or just search the extracted folder for image extensions.'
  - q: 'Can I pull out just the cover without extracting everything?'
    a: 'Yes. Most archive managers open a renamed EPUB and let you drag a single file out without a full extraction. The cover is usually the image the package file marks with properties="cover-image", and it is often simply named cover.jpg or cover.png.'
  - q: 'Why did my extracted folder contain no images at all?'
    a: 'Plenty of books genuinely have none — a plain novel may carry a cover and nothing else, or nothing at all. The other common case is DRM: a protected book''s image entries are encrypted, so they either refuse to unzip or come out as files no image viewer can open. There is nothing to fix in either case.'
  - q: 'Am I allowed to reuse the images I extract?'
    a: 'Extraction is a file operation, not a licence. The copyright in a cover or illustration stays with its artist and publisher, so keeping a copy for your own reference is very different from republishing it. For anything beyond personal use, the answer has to come from the rights holder, not from the zip tool.'
  - q: 'Why not just screenshot the page in my reading app?'
    a: 'A screenshot captures the image as your screen rendered it — scaled to the window, re-encoded, often with the page background attached. The archive already holds the original file at its full stored resolution, and pulling it out takes about the same effort as framing a good screenshot.'
draft: false
---

Somewhere in your library there is a book whose cover, map or illustrations you want as plain image files. The question of how to extract images from an EPUB keeps resurfacing — on MobileRead, on the ExifTool forum — and it has quietly grown a whole shelf of single-purpose utilities on PyPI and GitHub. Which is funny, because the honest answer needs no new software at all.

An EPUB is a zip archive. The pictures inside it are not woven into some binary book format — they are ordinary `.jpg` and `.png` files sitting in a folder, stored exactly as the publisher saved them. Anything that can open a zip can hand them to you, byte for byte.

## Why renaming to .zip works

EPUB's container format is borrowed wholesale from zip, with a few rules layered on top: a `mimetype` entry first, a `META-INF/container.xml` pointing at the package file, and only stored or Deflate compression allowed — the two methods every zip tool on earth speaks. The [EPUB 3.3 specification](https://github.com/w3c/epub-specs/blob/main/epub33/core/index.html) says the quiet part out loud: "As conformant ZIP archives, EPUB publications can be unzipped by many software programs, simplifying both their production and consumption."

So renaming a copy of the book to `.zip` changes nothing inside the file. It only tells your operating system which door to open. We have a whole tour of [what is inside an EPUB](/blog/what-is-inside-an-epub) if you want the full anatomy; for this job you only need one landmark — the content folder.

To have something concrete to take apart, I built a two-image book with our own comic converter this morning: two test plates, 38,594 bytes of PNG and 9,440 bytes of JPEG, zipped and dropped on the tool.

<figure>
<img src="/blog-media/extract-images-from-epub/cbz-to-epub-done.png" alt="The epub.studio CBZ to EPUB tool's finished state: a pink check mark above 'Your EPUB is ready', the line 'plates.epub · 39 KB · never left your device', and a Style it before downloading button." width="760" loading="lazy" />
<figcaption>plates.epub, built live from a 37,137-byte zip of two test images by our CBZ to EPUB converter.</figcaption>
</figure>

## Extract images from an EPUB, step by step

First, copy the book and rename the copy — `plates.epub` became `book.zip`. Then list or unzip it. Here is the real archive, every entry visible to a stock `unzip`:

```text
$ unzip -l book.zip
      251  META-INF/container.xml
      371  OEBPS/chapter-001.xhtml
      371  OEBPS/chapter-002.xhtml
     1134  OEBPS/content.opf
      424  OEBPS/nav.xhtml
    38594  OEBPS/page-0001.png
     9440  OEBPS/page-0002.jpg
      452  OEBPS/style.css
      519  OEBPS/toc.ncx
       20  mimetype
```

The two images are right there, at their original sizes, under their own names. Extract everything with a double-click, or take only the pictures in one line:

```text
$ unzip -j book.zip "OEBPS/*.png" "OEBPS/*.jpg" -d images-only
```

The folder names vary from book to book — `OEBPS` here, `OPS` or `item` elsewhere — so list first, then pull. What does not vary is the result. I compared both extracted files against the source images with `cmp`: identical to the byte, matching SHA-256 hashes. Not "looks the same". The same file.

That byte-identity is the entire argument for this route. A screenshot re-renders the image at your screen's resolution; an export re-encodes it. The archive hands you the original.

## Finding the cover among the files

In a picture book the images are the point, but in a novel you are usually hunting one file: the cover. The package file tells you which one it is. Open `content.opf` in any text editor and look for the marked manifest entry — in our test book:

```xml
<item id="res1" href="page-0001.png" media-type="image/png" properties="cover-image"/>
```

`properties="cover-image"` is EPUB 3's marker; older books point at the cover with a `<meta name="cover">` line instead. In practice you rarely need either, because most publishers name the file `cover.jpg` and it is the first image you see. And if your goal is to *replace* the cover rather than keep it, that is the one image job that does not need any unzipping — our cover editor overwrites the file inside the archive directly, though it will not hand you the old one on the way out.

## Why converting is not extracting

A tempting shortcut is to convert the book to some friendlier format and harvest the pictures there. Measure that idea before trusting it. I ran the same `plates.epub` through our EPUB to DOCX converter, live:

<figure>
<img src="/blog-media/extract-images-from-epub/epub-to-docx-done.png" alt="The epub.studio EPUB to DOCX tool's finished state: a pink check mark above 'Your DOCX is ready', the line 'plates.docx · 8 KB · never left your device', and a Download DOCX button." width="760" loading="lazy" />
<figcaption>The same two-image book through EPUB to DOCX: a 40,077-byte EPUB becomes an 8,496-byte Word file — with no images in it.</figcaption>
</figure>

The output has no `word/media/` folder at all. Our converter extracts text blocks and deliberately skips image blocks rather than mangle them — the `case 'image': break` is right there in the source, with a comment saying so — and since this particular book has no text either, the Word file arrives essentially empty. A 40,077-byte book became an 8,496-byte document and the 48 kilobytes of pictures went nowhere. The same text-first extraction feeds our TXT export. Conversion answers "what does the book say"; it is the wrong tool for "what does the book carry".

## What extraction cannot give you

Three honest limits. First, DRM. A book locked by a store does not unzip into usable assets — the entries are encrypted, and this route neither works on them nor should be bent into working; [how ebook DRM works](/blog/ebook-drm-explained) is its own post. Second, quality: extraction gives you exactly what the publisher packed, so if the images were downscaled before the book was built, no amount of unzipping recovers what was never there. Third, order and naming: a zip listing is alphabetical, not narrative. For a 400-page fixed-layout art book where reading order and page sides matter, that stops being trivial — dedicated tools like [epub2zip](https://github.com/mixcode/epub2zip) exist precisely to walk the book's navigation and export images in proper sequence. For a cover and a handful of plates, the rename does the job in under a minute.

One more boundary worth naming: if your "EPUB" arrived with the wrong label in the first place, the problem is upstream of extraction — we have covered the [EPUB that downloads as a zip](/blog/epub-downloaded-as-zip) separately.

## Going the other way

The symmetry is worth knowing. If a zip of images can come out of a book, a zip of images can become one: that is literally what built this post's test file. Drop a folder of scans or plates — zipped, no renaming needed — on our [CBZ to EPUB converter](/cbz-to-epub) and each image becomes a page in a valid, readable book, converted entirely in your browser. Extraction and construction are the same trick, run in opposite directions.
