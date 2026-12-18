---
title: 'Multiple authors in an EPUB: why only one name shows'
excerpt: 'An EPUB with multiple authors keeps showing just one of them. Where co-author and translator credits actually live in the file, and how to put them right.'
category: 'Fix it'
ogImage: '/blog-og/epub-multiple-authors.png'
date: 2026-12-18
author:
  name: 'Shahid Ansari'
  initial: 'S'
tools:
  - epub-metadata-editor
  - epub-validator
howToTitle: 'How to fix the credits in a multi-author EPUB'
howTo:
  - t: 'Read what the file actually says'
    d: 'Unzip the EPUB or drop it on a validator and find the metadata block in the .opf file. Count the dc:creator elements — the shelf can only show names that are really there.'
  - t: 'Give each author their own dc:creator element'
    d: 'One element per person, in display order — the first one listed is the primary author. Never pack two names into one element with an ampersand.'
  - t: 'Credit the translator or editor as dc:contributor'
    d: 'Add a dc:contributor element with the person''s name, and a meta refinement with scheme="marc:relators" carrying the role code — trl for translator, edt for editor.'
  - t: 'Validate the edited book'
    d: 'Re-zip carefully (mimetype first, uncompressed) and run the file through an EPUB validator. A correct multi-creator block passes cleanly.'
faqs:
  - q: 'Can an EPUB file have more than one author?'
    a: 'Yes. The format has supported it from the start: each person gets their own dc:creator element in the package metadata, and the order of the elements sets the display priority. The limit you run into is almost always the software around the file — forms with a single author box, and shelves that read only the first element.'
  - q: 'How do I credit a translator in an EPUB?'
    a: 'Add a dc:contributor element carrying the translator''s name, then a meta refinement with scheme="marc:relators" and the value trl. That is the machine-readable way to say "this person translated it, they did not write it". A translator credit on the title page of the book is worth having too, since more people will see it there.'
  - q: 'Why does my ereader show only the first author?'
    a: 'Because the reading system decides how to display creators, and many simply take the first dc:creator element and stop. The second name is still in the file — it is parsed over, not deleted. Our own tools behave the same way, which is exactly why the fix is to make sure the first element is the name you most want seen.'
  - q: 'Is writing both names in one author field good enough?'
    a: 'It shows both names, but the file now claims one author whose name happens to contain an ampersand. Anything that files, sorts or deduplicates by author treats that string as a single person, so the book will not group with either author''s other work. Two people means two dc:creator elements.'
  - q: 'Will readers actually display the translator credit?'
    a: 'Mostly no. The role refinement is machine-readable metadata, and in our tests even validators that accept it happily say nothing about it. Add the credit because it is correct and because library software can use it — but put the translator''s name on the title page as well if you want human beings to see it.'
draft: false
---

The file says two names. The shelf shows one. A co-written novel lands in a
reading app and only the first author survives the import; the second might as
well not exist. Or the book is a translation, and the translator — who chose
every English word in it — is nowhere in the metadata at all. This question
keeps resurfacing on MobileRead in a dozen shapes: multiple authors in an EPUB
that display as one, co-author credits that vanish on one device and survive
on another, a translator listed as if they wrote the book.

What makes it maddening is that the format is not the problem. EPUB has had a
perfectly good answer for multiple authors since before most of the apps
displaying them existed. The problem is everything around the format: forms
with one author box, converters that write one name, shelves that read one
name. This post walks the whole chain — what the file can say, who ignores
which part of it, and the repair — with the receipts from our own tools along
the way.

## How an EPUB stores multiple authors

The [EPUB 3.3 specification](https://www.w3.org/TR/epub-33/#sec-opf-dccreator)
is unambiguous. Authors go in `dc:creator`, one element per person: "If an
EPUB publication has more than one creator, EPUB creators should specify each
in a separate dc:creator element." Order is not decoration — "the document
order of dc:creator elements in the metadata section determines the display
priority, where the first dc:creator element encountered is the primary
creator." The spec's own example is Lewis Carroll first, John Tenniel second.

People who shaped the book without writing it — translators, editors,
illustrators — get `dc:contributor`, which the spec defines for anyone who
"played a secondary role in the creation of the content". And because a bare
name says nothing about what the person did, either element can carry a role
refinement: a `meta` tag pointing back at the name, with a code from the MARC
relators vocabulary saying *translator* or *editor* precisely.

A correctly credited translation looks like this — this is the exact metadata
block of a test book built for this post:

```xml
<dc:creator id="creator01">Iris Vane</dc:creator>
<dc:creator id="creator02">Tom Castle</dc:creator>
<dc:contributor id="contributor01">Lena Brook</dc:contributor>
<meta refines="#contributor01" property="role"
      scheme="marc:relators">trl</meta>
```

The common role codes, for reference:

| Person | Element | MARC role code |
| --- | --- | --- |
| Author, co-author | `dc:creator` | `aut` (or none) |
| Translator | `dc:contributor` | `trl` |
| Editor | `dc:contributor` (or `dc:creator`) | `edt` |
| Illustrator | `dc:creator` or `dc:contributor` | `ill` |

The codes are not a niche convention. [Readium's metadata parsing
rules](https://github.com/readium/readium-2/blob/master/streamer/parser/metadata.md)
— the plumbing under a long list of reading apps — map `trl` to *translator*
and `edt` to *editor* whichever element carries them, and map a role-less
`dc:creator` to *author*. The machinery for proper credits exists end to end.
EPUB 2 did the same job with an `opf:role` attribute on the element itself,
which is why very old books carry their roles in a different place.

## The reading side only promises to read the first name

Here is the part the spec leaves open: how creators are *displayed* is the
reading system's decision. Nothing forces an app to show more than one name,
and plenty don't. The MobileRead archive is full of the consequences —
shelves that show only the first author, apps that bucket co-written books
under a generic "multiple authors" entry, second names that appear in one
app and not another. Same file, different parsers.

We can demonstrate the mechanism precisely, because our own tools do it. Our
EPUB parser takes the **first** `dc:creator` it finds and stops — one line of
code, and honestly a common one. Drop the three-name test book above on our
metadata editor and the form pre-fills with "Iris Vane". Tom Castle and Lena Brook are in the file; the form simply has nowhere
to put them.

<figure>
<img src="/blog-media/epub-multiple-authors/editor-prefill.png" alt="The epub.studio metadata editor with duet.epub loaded: the Title field reads Specimen, Translated, the Author field shows only Iris Vane, Language shows en, Publisher is empty, above a Save changes button." loading="lazy" />
<figcaption>Our own metadata editor reading the two-author test book: the form shows the first creator and nothing else — the same first-name-wins parsing the complaints describe.</figcaption>
</figure>

That single screenshot is the whole symptom in miniature. When a shelf shows
one name, the second author has usually not been stripped from the file —
it is sitting in the OPF, parsed over. Which is also why the practical rule
for co-authors is blunt: the name in the **first** element is the one you can
rely on every reader to show, so put the primary author there deliberately.

## Conversion is where the second name never gets in

Display is only half the story. The other half is that most converted books
never had a second name to lose.

Our converters are typical. The OPF writer behind every to-EPUB tool on this
site emits exactly one `<dc:creator>` element — a Word manuscript, a Markdown
file or a text file arrives with no reliable author field, so the book is
born saying `<dc:creator>Unknown</dc:creator>`, singular. There is no
code path that writes a second creator, a contributor or a role refinement.
A manuscript with two authors on the title page becomes a file that
structurally claims one unknown author, and every pipeline we have examined
in this series behaves the same way about credits: structure that isn't in
the input's metadata doesn't materialise in the output's.

The workaround people reach for — typing "Iris Vane & Tom Castle" into a
single author field — produces something that *looks* right on screen and is
wrong in the file. That is one `dc:creator` element whose text happens to
contain an ampersand: one person with a strange name. Everything downstream
that files or groups books by author — the mechanics we covered in
[how ebooks alphabetise authors](/blog/epub-author-sort) — now treats the
pair as a third, separate identity, and the book sits on a shelf next to
neither author's other work.

## The repair, proven end to end

The fix is fifteen minutes with a text editor, and it validates. We built the
three-name block above by hand into a copy of our standard test book —
unzipped it, added the second `dc:creator`, the `dc:contributor` and the
role refinement, re-zipped it with the `mimetype` entry first and
uncompressed — and dropped it on our [EPUB validator](/epub-validator), live:

<figure>
<img src="/blog-media/epub-multiple-authors/validator-duet.png" alt="The epub.studio validator result for duet.epub: a check mark, the heading This EPUB is valid, and one OK line reading No problems found. This EPUB is structurally valid." loading="lazy" />
<figcaption>The hand-edited two-author, one-translator book passing the live validator — the credits block above is exactly what is inside this file.</figcaption>
</figure>

If hand-editing a zip archive is further than you want to go, the honest
division of labour is this: a metadata editor fixes the names that are
already there; the structural work of *adding* a person still needs the file
opened up. When we ran the test book through our own editor and corrected
the first author's name to "Iris A. Vane", the output was surgically narrow
— the first `dc:creator` rewritten, and Tom Castle's element, Lena Brook's
contributor line and her role refinement untouched, with every other file in
the archive byte-identical. If your co-author or translator credit is
already in the file, editing around it won't destroy it.

## What this can't do

Three limits worth knowing before you spend an evening on metadata.

**No form we know of adds the second person.** Our editor has one author
field and edits the first creator element, full stop. Calibre users on
MobileRead report the equivalent experience there — a translator field
doesn't exist in the standard edit-metadata screen. Adding a person is
hand-editing or specialised tooling, today.

**Role refinements are for machines, and most machines shrug.** Our
validator accepts the `trl` refinement and says nothing about it; most
reading apps display nothing either. The credit is still worth writing —
it is correct, permanent, and library systems that understand MARC roles
can use it — but if you need *people* to see the translator's name, put it
on the title page too, where no parser can lose it.

**Fixing metadata fixes future imports, not past ones.** Most apps cache
credits at import. If a shelf shows a [wrong author
name](/blog/epub-shows-wrong-title) after you've repaired the file, remove
the book and re-add it rather than assuming the edit failed.

The place to start, as ever, is knowing what your file actually says. Drop
it on the [metadata editor](/epub-metadata-editor) — if the author box shows
one name, an ampersand hybrid, or "Unknown", you now know exactly which of
the three repairs above the book needs.
