---
title: 'Ebook front matter: what goes where, and why'
excerpt: 'Title page, copyright, dedication — the order of ebook front matter is a convention, not a rule. What the spine really controls, tested on our own tools.'
category: 'Formats explained'
ogImage: '/blog-og/ebook-front-matter.png'
date: 2026-12-13
author:
  name: 'Mofid Ansari'
  initial: 'M'
tools:
  - docx-to-epub
  - merge-epub
  - epub-validator
faqs:
  - q: 'Does the copyright page have to come right after the title page?'
    a: 'No. Print convention puts it there, but nothing in the EPUB format enforces any order — the spine plays whatever sequence you give it. Standard Ebooks deliberately moves its copyright page to the very end of the book as back matter. Early is conventional; last is a legitimate choice that gets readers to chapter one sooner.'
  - q: 'Why does my ebook open past the title page?'
    a: 'Reading apps look for a start-of-content marker — the bodymatter entry in the landmarks nav — and open the book there, deliberately skipping the front matter. The title page is still in the file; paging backwards reaches it. If a book opens somewhere strange, that marker is usually what is mispointed.'
  - q: 'Is a half title page worth keeping in an ebook?'
    a: 'It solves a print problem — protecting the typeset title page at the top of an unbound stack — that ebooks do not have. It survives mostly as a structural marker: Standard Ebooks keeps it and uses it to flag where the body matter starts. Most converted ebooks simply never had one, and no reader misses it.'
  - q: 'Where does the table of contents go in an EPUB?'
    a: 'Every EPUB must carry a machine-readable nav document, and reading apps surface it through their own contents menu. Whether the book also shows a visible contents page in the reading flow is your choice — some publishers omit it from the spine entirely, because the menu already does the job better than a page can.'
  - q: 'Will a converter keep my front matter separate from the chapters?'
    a: 'Only if it can tell the difference, and typed paragraphs give it nothing to go on. Our Word converter splits chapters at Heading 1, so everything before the first heading lands in one generic opening chapter. Give the title page, copyright and dedication a heading each, or add those pages after converting.'
draft: false
---

Every manuscript arrives at the same small puzzle: what order do the front
pages go in? Print has had a settled answer for a century — half title, title
page, copyright on its back, dedication, epigraph, contents — and most of what
you will read about ebook front matter simply repeats that list. But an ebook
has no facing pages, no "first left-hand page" to park the copyright on, and
reading apps open the book past the whole section anyway.

The question keeps resurfacing on MobileRead, where the long-running threads
go further than *what order* — one argues the ebook title page should not
exist at all, since every reading app already shows the title, author and
cover before the book is even opened.

So this post does two jobs: it gives you the conventional order and where the
real decisions hide, and then it shows — on files built and converted live on
our own tools this run — what actually happens to front matter when a
manuscript is converted and when two books are merged.

<div class="callout">
<div class="callout-kicker">The short answer</div>
Cover, title page, copyright, dedication, epigraph, then the body — the print
order still works, and nothing in the format enforces it. The real ebook
decisions are different ones: whether the contents deserve a visible page at
all, and whether the copyright notice is worth the first impression it
occupies.
</div>

## The conventional order of ebook front matter

[Standard Ebooks' style manual](https://standardebooks.org/manual/latest/3-the-structure-of-an-ebook)
— one of the few ebook-native structure guides with its reasoning in public —
opens with the three-part frame: "Books consist of three major partitions:
Front Matter, Body Matter, and Back Matter." Its front-matter list runs cover,
title page, imprint, dedication, epigraph, acknowledgements, foreword,
preface, introduction, and then the half title, with a rule print typesetters
would recognise: "In books which include front matter, the half title page
marks the start of the body matter."

That is the convention. Here is what each piece actually becomes in an ebook:

| Section | Print habit | In an ebook |
|---|---|---|
| Cover | the physical cover | an image flagged in metadata; shown on the shelf, often not in the reading flow |
| Title page | first right-hand page | one small page — and some producers argue for dropping it |
| Copyright | back of the title page | anywhere; Standard Ebooks puts it dead last |
| Dedication, epigraph | after the copyright | unchanged, if you keep them |
| Contents | printed page list | the reading app's own menu; a visible page is optional |
| Half title | marks the body's start | survives as a structural marker, when it survives |

## The order is the spine, nothing else

Inside the file there is no front-matter zone. The
[EPUB 3.3 specification](https://www.w3.org/TR/epub-33/) defines the spine as
"an ordered list of manifest item references that represent the default
reading order" — and that list is the whole mechanism. A title page is a spine
entry. Chapter twelve is a spine entry. The order you want is the order you
put them in, full stop. (The package file holding that list is mapped in
[what is inside an EPUB](/blog/what-is-inside-an-epub).)

What makes a title page *identifiably* a title page is a label, not a
position. The format's
[structural semantics vocabulary](https://www.w3.org/TR/epub-ssv-11/) defines
`frontmatter` as "preliminary material to the main content of a publication,
such as tables of contents, dedications, etc." and gives each section its own
term — `titlepage`, `halftitlepage`, `copyright-page`, `dedication`,
`epigraph` — applied with an `epub:type` attribute on the section. A separate
landmarks list tells apps where `bodymatter` begins, which is the machinery
behind books that open at chapter one; that start-position pin has
[a post of its own](/blog/epub-opens-at-wrong-page).

To check the full wiring, we hand-built a 3,539-byte fixture this run —
`frontbook.epub`: title page, copyright, dedication and half title as four
labelled spine entries, two chapters, and a landmarks entry pointing
`bodymatter` at chapter one. The live [EPUB validator](/epub-validator)
passes it:

<figure>
<img src="/blog-media/ebook-front-matter/validator-frontbook.png" alt="The epub.studio EPUB validator's report: a check mark, the verdict 'This EPUB is valid', and the line 'No problems found. This EPUB is structurally valid.'" width="760" loading="lazy" />
<figcaption>frontbook.epub — four semantic front-matter sections ahead of two chapters — passing the live validator.</figcaption>
</figure>

It would also pass with the copyright page filed between chapters seven and
eight. The validator checks the container's structure, not editorial
convention — no tool knows what order your book *ought* to be in.

## What ebooks quietly drop

Three pieces of print front matter are genuinely up for debate in an ebook,
and the arguments are worth knowing before you copy the print order.

**The contents page.** Standard Ebooks states its position outright: "the
table of contents is omitted from the ebook's spine and is instead presented
to the reader via their ereader's ToC feature." The machine-readable nav
document is mandatory either way — the choice is only whether readers *also*
page past a visible list that the app's menu already renders better.

**The copyright page's position.** The same manual notes that "copyright
pages are usually part of the front matter of a book, but in the case of
Standard Ebooks productions they are back matter, and the last item in the
book." Moving it is not corner-cutting; it is a decision about what a reader
meets in the first thirty seconds — and in a retail sample, where the first
pages are all a browser gets.

**The title page and half title.** The MobileRead case against them is that
the shelf, the store listing and the app header already carry the title and
author. The case for keeping a title page is that files outlive shelves —
a bare EPUB passed along for years still introduces itself. The half title
has the weakest claim: it exists to protect a printed title page at the top
of an unbound stack, a hazard your file does not face.

## Conversion flattens the front — we tested it

Convention only matters if it survives production, so we built a
1,754-byte `manuscript.docx` the way manuscripts are actually typed: title,
publisher, copyright line and dedication as four plain paragraphs, then two
chapters under Heading 1. Dropped on the live Word converter, it became a
3,523-byte EPUB:

<figure>
<img src="/blog-media/ebook-front-matter/docx-to-epub-manuscript.png" alt="The epub.studio DOCX to EPUB tool's finished state: a check mark above 'Your EPUB is ready', the line 'manuscript.epub · 3 KB · never left your device', and a Style it before downloading button." width="760" loading="lazy" />
<figcaption>manuscript.docx → manuscript.epub, converted live this run by our Word-to-EPUB tool.</figcaption>
</figure>

The output's contents list reads: *Manuscript · Chapter 1 · Chapter 2*. All
four front-matter lines were swept into one opening file, `chapter-001.xhtml`,
titled with the document's filename — because the converter splits chapters
at each Heading 1, and everything before the first heading forms the first
chunk. No `titlepage`, no `copyright-page`, no landmarks: the generated nav
is a plain contents list. Your front matter is still *there*, but as far as
the format is concerned it is now an oddly named chapter.

The fix costs nothing: give each front-matter section its own Heading 1
before converting, and each becomes its own page in the spine, in your order.
They still carry no semantic labels — our converter does not emit
`epub:type` — but the structure and the sequence are yours.

## Merging puts a title page in the middle of the book

The other place order breaks is combining files. We merged the 5,183-byte
`specimen.epub` with `frontbook.epub` on the live [merge tool](/merge-epub):

<figure>
<img src="/blog-media/ebook-front-matter/merge-specimen-frontbook.png" alt="The epub.studio Merge EPUBs tool's finished state: a check mark above 'Your merged EPUB is ready', the line 'merged.epub · 9 KB · never left your device', and a Download EPUB button." width="760" loading="lazy" />
<figcaption>specimen.epub + frontbook.epub → merged.epub, 8,777 bytes, merged live this run.</figcaption>
</figure>

The 13-chapter result is instructive. The merge writes its own divider —
a generated page with the second book's title and author — and then the
second book's title page, copyright, dedication and half title follow as
chapters 008 through 011, in the middle of the merged book. The `epub:type`
labels survive inside the copied markup, but the regenerated nav is a flat
contents list with no landmarks, so nothing machine-readable distinguishes
front matter any more.

None of that is a malfunction. The second book's front matter genuinely *is*
mid-book now; a merge cannot know which ceremonial pages you meant to keep.
The practical rule: strip the front matter you do not want duplicated before
merging, and let one title page open the combined book.

## Order it on purpose

The honest summary is that ebook front matter has one hard rule — the spine
plays in order — and a stack of soft conventions you are free to bend, the
way Standard Ebooks bends the copyright page to the back. Decide what a
reader should meet first, give every section you are keeping its own
heading, and the machinery follows. If your manuscript starts in Word, set
those headings up before you drop it on our
[Word-to-EPUB converter](/docx-to-epub) — the chapter split follows your
Heading 1s, and so, therefore, does your front matter.
