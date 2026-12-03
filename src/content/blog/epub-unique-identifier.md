---
title: 'EPUB unique identifier: why readers mix up your books'
excerpt: 'The EPUB unique identifier decides which book a reader thinks it has. Share one ID and books overwrite each other; mint new ones and duplicates pile up.'
category: 'Fix it'
ogImage: '/blog-og/epub-unique-identifier.png'
date: 2026-12-03
author:
  name: 'Shahid Ansari'
  initial: 'S'
tools:
  - epub-validator
  - epub-metadata-editor
  - txt-to-epub
howToTitle: 'How to find and fix a duplicate EPUB identifier'
howTo:
  - t: 'Open the package document'
    d: 'Unzip the EPUB (or open it in Sigil or Calibre''s editor) and find content.opf. The dc:identifier line near the top is the book''s identity.'
  - t: 'Compare the two books'
    d: 'Do the same for the book it is fighting with. If the dc:identifier values are character-for-character identical, you have found the fault.'
  - t: 'Give one book a new identifier'
    d: 'Replace the value in one of the two files with anything unique — a fresh urn:uuid is the usual choice — and keep the id="…" attribute as it was.'
  - t: 'Update toc.ncx to match'
    d: 'If the book carries a toc.ncx, change its dtb:uid value to the same new string, or epubcheck will report the mismatch as NCX-001.'
faqs:
  - q: 'Does the identifier in an EPUB have to be an ISBN?'
    a: 'No. The specification requires an identifier that is unique to the publication, but it does not say what kind. An ISBN, a DOI or a random urn:uuid all qualify, and a book can carry several identifiers as long as one is marked as the primary. Most conversion tools write a urn:uuid because it can be generated offline with no registry involved.'
  - q: 'Why does my e-reading app show two copies of what is clearly the same book?'
    a: 'Usually because the file was exported twice and each export carries a different identifier. An app that keys its library on the identifier has no other way to know the two files are the same work, so it shelves both. Deleting one copy and keeping the file you intend to read is the practical fix; the durable fix is to stop re-exporting once a book is final.'
  - q: 'Will changing the identifier break the book?'
    a: 'The book itself opens exactly as before — the identifier is one line of metadata, not a checksum. Two things do change: a toc.ncx that carries the old value in dtb:uid will fail epubcheck with NCX-001 until it is updated to match, and any reading app that stored bookmarks against the old identifier will treat the edited file as a brand-new book.'
  - q: 'Does editing the title or author change the identifier?'
    a: 'Not in any well-behaved tool. The specification says new identifiers should not be issued for minor revisions such as updating metadata or fixing errata, and our own metadata editor follows that: it rewrites five descriptive fields and leaves the identifier line untouched. A retitled book keeps its identity.'
  - q: 'Can a validator catch two books that share one identifier?'
    a: 'No, and not because validators are lazy. A validator sees one file at a time, and a duplicated identifier is only a fault in the context of the other book sitting on the same shelf. Each file on its own is perfectly valid — our validator checks that an identifier is present, which is all a single-file check can honestly do.'
draft: false
---

The symptom reads like a haunted library: you load a new EPUB onto your
reading app and it opens somewhere in the middle of a different book, at
another book's bookmark. Or the new book doesn't appear at all — it has
silently replaced one you were halfway through. Threads describing exactly
this have been accumulating on MobileRead since at least 2014, and the cause
is almost always one invisible line: the EPUB unique identifier. Two files
that claim the same identity, or one book that keeps changing its own.

Both directions go wrong, and they go wrong in opposite ways. Two books
sharing one identifier get merged; one book with a different identifier in
every export gets duplicated. This post is about that one line — where it
lives, who reads it, and how both failures look from the inside of real
files we built and broke this run.

## What the unique identifier actually identifies

Inside every EPUB's package document — the `content.opf` file — sits a
`dc:identifier` element, and the `<package>` element's `unique-identifier`
attribute points at it. Here is the one our own [TXT to EPUB
converter](/txt-to-epub) wrote today:

```xml
<package xmlns="http://www.idpf.org/2007/opf" version="3.0" unique-identifier="bookid">
  <dc:identifier id="bookid">urn:uuid:fc630bd8-115c-4c21-a995-7e9c58b0e238</dc:identifier>
```

The [EPUB 3.3
specification](https://github.com/w3c/epub-specs/blob/main/epub33/core/index.html)
is blunt about what this value is for: it must be "unique to one and only
one" EPUB publication. It is the book's identity, not its filename — a
reading system that wants to know whether two files are the same work has
nothing better to go on. The spec pairs it with a `dcterms:modified`
timestamp (earlier EPUB 3 releases called the pair the *release
identifier*), so identity plus date distinguishes "the same book, updated"
from "a different book".

And the spec says when the identifier should move: as rarely as possible.
EPUB creators "should not issue new identifiers when making minor revisions
such as updating metadata, fixing errata", while significant revision or
abridgement of the content requires a new one. Fix a typo: same book. Cut
three chapters for a sampler: new book.

## Two books, one identifier

The overwrite cases in those forum threads — one book replacing another,
bookmarks bleeding across — come from files that violate the "one and only
one" rule. It happens in the wild more than it should: one 2014 MobileRead
thread traced two books that kept replacing each other to
`content.opf` files carrying character-for-character identical
`dc:identifier` values — books as delivered, not books anyone had edited. A reading system that keys its shelf on the
identifier is doing the correct thing with poisoned input: as far as it can
tell, the second file *is* the first book, so it inherits the first book's
slot, position and bookmarks.

We rebuilt the fault to see whether anything downstream would object. We
took `specimen.epub` (5,183 bytes, identifier `urn:uuid:501f8bcd-…`),
retitled it *A Completely Different Book*, rewrote its opening chapter
heading, and repacked it as `another-book.epub` (5,247 bytes) — different
title, different text, byte-for-byte the same identifier. Then we ran it
through our live validator:

![The EPUB validator reporting 'This EPUB is valid — no problems found' on another-book.epub, a book deliberately given a different book's identifier.](/blog-media/epub-unique-identifier/validator-same-id-pass.png)

A clean pass, and that is not a gap in this particular tool. A validator —
ours, or epubcheck — sees one file at a time, and each of these files is
individually flawless. The duplication is only a fault *between* files, and
nothing inside one archive can know what is sitting next to it on your
shelf. Which is exactly why the fault survives all the way to the device,
where the shelf is finally assembled and the collision finally shows.

## One book, a new identifier every export

The opposite failure is quieter and far more common, because converters
cause it by design. When a conversion tool builds a fresh package document
and the source carries no identifier to inherit, the only safe move is to
mint one. Ours does exactly that — the writer falls back to
`urn:uuid:` plus a random UUID, generated offline, one per book. So we
converted the identical 1,550-byte manuscript twice, two seconds apart, with
our live converter:

```text
run 1 → specimen.epub (5,188 B)
  <dc:identifier id="bookid">urn:uuid:fc630bd8-115c-4c21-a995-7e9c58b0e238</dc:identifier>
run 2 → specimen.epub (5,183 B)
  <dc:identifier id="bookid">urn:uuid:f957f905-3fd5-4b1b-96fd-eaebbdb00705</dc:identifier>
```

Same words, same title, two identities. To any identifier-keyed library
those are two unrelated books: load both and you get duplicates; replace the
old file with the new export and your reading position evaporates, because
it was stored against an identifier that no longer exists. The spec's
"as infrequently as possible" is aimed at exactly this — but a converter
meeting a source with no identifier has no history to preserve, and a random
UUID is the honest choice. The practical consequence lands on the workflow
instead: treat exports as disposable until the book is final, and once it is
shipped, stop regenerating it.

The same logic, pointed the other way, is why metadata edits must *not*
touch the line. Our [metadata editor](/epub-metadata-editor) rewrites five
descriptive fields — title, author, language, publisher, description — and
has no code path that touches `dc:identifier`. That is the spec's
minor-revision rule made mechanical: retitle the book and it keeps its
identity, its shelf slot, and in identifier-keyed apps its bookmarks.

## Seeing it, and fixing it, by hand

The identifier hides from most interfaces — reading apps don't display it,
and metadata editors (ours included) deliberately don't offer it — so when
two books fight, you go to the source. An EPUB is a ZIP: unzip it, or open
it in a source editor like [Sigil](/blog/sigil-epub-editor), and read the
`dc:identifier` line in `content.opf`. Do it for both books. If the values
match, change one — any unique string works, a fresh `urn:uuid` is
conventional — and leave the `id="bookid"` attribute alone, because the
`unique-identifier` attribute up top refers to it.

One trap waits in older books: the legacy `toc.ncx` navigation file carries
its own copy of the identifier in a `dtb:uid` meta, and epubcheck flags a
mismatch between the two as NCX-001 — a code we unpack in [the epubcheck
error guide](/blog/epub-validation-errors-explained). Our own writer avoids
the drift by construction, filling `dtb:uid` and `dc:identifier` from the
same variable; hand edits have to keep the pair in step manually.

Where this *isn't* the fault, be realistic. The 2020-era device threads
about one book overwriting another during a Calibre-to-Kobo transfer mostly
turned out to be filename collisions in the send-to-device template, not
identifier collisions — same symptom, different key. And a missing
identifier is a different fault again: the format requires `dc:identifier`,
`dc:title` and `dc:language` outright, and strict readers refuse files
missing any of the three.

That last case is the one a single-file check genuinely can catch, and it is
worth thirty seconds before you blame a shelf collision: run the book
through the [EPUB validator](/epub-validator), in your browser, and it will
tell you whether an identifier is present and the package well-formed —
which is every claim about identity one file, on its own, can prove.
