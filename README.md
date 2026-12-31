# Bybel

Die Bybel as 'n boek om deur te blaai (AOV, KJV, BSB), met kruisverwysings, notas, preke en 'n leesregister.
Werk sonder internet sodra dit een keer oopgemaak is.

## What is in here

```
index.html            the reader (the program only)
leesregister.html     the reading register
sw.js, manifest.webmanifest, icons   what makes it installable and offline
fonts/                the typeface
data/catalog.json     the list of translations
data/base.v1.json     book names, chapter and verse numbering
data/aov.v1.json      one file per translation
data/kjv.v1.json
data/bsb.v1.json
data/orig.v2.json     Hebrew Old Testament and Greek New Testament (TR)
data/sbl.v2.json      Greek New Testament (SBLGNT); its Old Testament is the Hebrew
data/byz.v2.json      Greek New Testament (Byzantine Textform), with Strong's numbers and parsing; OT the Hebrew
data/na.v2.json       Greek New Testament (NA27/UBS4 readings), with Strong's numbers and parsing; OT the Hebrew
data/xrefs.v1.json    the cross-references
data/strongs.v1.json  Strong's dictionary (Hebrew and Greek)
data/tags-kjv.v1.json Strong's numbers for each word of the KJV
data/tags-heb.v1.json Strong's numbers and parsing for each Hebrew word
data/tags-grk.v1.json Greek words with Strong's numbers and parsing (BSB interlinear), for the KJV's NT
data/defs.v1.json     BDB outlines and short definitions (BSB interlinear)
data/tags-bsb.v1.json each BSB word linked to the Hebrew or Greek word it renders
data/tags-hbsb.v1.json Strong's numbers and parsing of the BSB's Hebrew words
data/tags-aov.v3.json links of each AOV word (before the text corrections) to the Hebrew or Greek (machine alignment, to be corrected): New
                      Testament from build/align_nt.py, Old Testament from build/align_ot.py (run in that order:
                      align_nt.py writes tags-aov.v2.json, which align_ot.py reads; both need: pip install eflomal)
data/aov.v2.json      the AOV text with the corrections in build/aov_fixes.json (made by build_data2.py; aov.v1.json is
                      the text as the source reads, which the alignment scripts use)
data/tags-aov.v4.json the links with those corrections carried through (build/fix_aov.py, after align_ot.py, from v3)
data/tags-aov.v5.json v4 plus the Afrikaans verb groups (build/aov_verbs.py, after fix_aov.py): an unlinked "het" goes
                      to the verb of its clause (the ge-… participle first), an unlinked subject pronoun (ek, jy, u,
                      hy, sy, ons, julle, hulle) to the verb of its clause that carries that person and number, or to
                      the Hebrew/Greek pronoun if that stands on its own; links already there are not changed
data/tags-aov.v6.json v5 plus "van" in the Old Testament (build/aov_van.py, after aov_verbs.py): an unlinked "van" goes
                      to the absolute of a Hebrew construct chain, i.e. to the Hebrew word of the noun after it when
                      that word directly follows one in the construct state; links already there are not changed
data/tags-aov.v7.json v6 plus (build/aov_neg_inf.py, after aov_van.py) the double negation: an unlinked "nie" takes the
                      link of the negating word before it in its sentence part (nie, geen, niks, nooit, niemand…), or
                      the Hebrew/Greek negation if no AOV word renders it yet; and the infinitive: "te" takes the link
                      of the verb right after it (before "word"/"wees": the one before it), "om" that of its "te";
                      links already there are not changed
data/tags-aov.v8.json v7 plus (build/aov_small.py, after aov_neg_inf.py) the small words that render something inside a
                      Hebrew/Greek word: object and possessive pronouns go to the word with the matching suffix
                      (Greek: the pronoun), prepositions to the next word when it has a preposition prefix (Greek: the
                      fitting case), "die" and "'n" to their noun, sal/sou/laat/kan/moet/mag/wil/kon/wou/moes to the
                      verb of their clause, and is/was/word/wees to a passive verb of their clause; links already there
                      are not changed
data/tags-aov.v1.json the first draft, kept so that verses approved under it keep their links (read once)
boeke.html            the library: other Christian books on their own shelves
data/library.json     the books in the online library
data/books/           one file per online book
vendor/pdfjs/         PDF.js, which reads a PDF when one is added to the library
tekste.html           the Greek New Testaments compared (TR, Byzantine, Nestle 1904, Westcott-Hort, NA27, SBL)
data/nt-compare.v3.json  the six Greek texts, verse by verse, for tekste.html
boek-sjabloon.md      a template for writing a book in Markdown (see "The library")
home.html, privacy.html, terms.html, page.css   the app's homepage, privacy policy and terms (for Google's sign-in screen)
```

A phone downloads the program, the numbering and the AOV when it is installed. Another translation or the
cross-references are downloaded the first time they are chosen, and kept on the phone after that.
If a kept file cannot be read (for instance a mobile-data or login page that arrived in its place), the app deletes it
and fetches it fresh once; the offline copy only keeps a data file that really is JSON. If it still fails, the message
says why (no connection, an error from the site such as 404, or not the Bible file).

## The planner (beplanner.html)

The calendar button on the bookshelf opens the planner. Like the link tools, it shows only on a device connected to
Google Drive that has synced at least once (only the Google project's testers can connect); elsewhere the page says so.
The planner is one base (Kind van God: Word, prayer, a psalm, every day) and
14 roles, each studied once a week, two a day (morning and evening): Sunday Lidmaat/Ouderling, Monday Man/Pa, Tuesday
Student/Seun, Wednesday Baas/Dienskneg, Thursday Burger/Rentmeester, Friday Broer/Vriend, Saturday Getuie/Heerser.
Week 1 is Sunday 3 January 2027 (52 weeks, then the cycle starts again); Week 0 (five framing studies) runs from the
evening of 31 December 2026 to 2 January 2027.

- **Today**: the base (Word ticks itself when the reading register has a reading on that day), the day's two studies
  (Notes holds the four questions: given, love, prayer, one step; Begin starts the timer), whom to pray for, at most three
  chunks for the day, and running totals (faithful days, studies done of 728, hours this week). *Minimum faithful day*
  shrinks the page to one chapter, prayer for one, one small step; it counts as a faithful day.
- **Roles**: an inbox and each role's own tasks; the star puts a task among today's three.
- **Time**: every timer run and hand-made entry, filtered by dates, role and client, with a CSV export (opens in Excel).
  Clients are edited at the bottom of that page; a client is asked only for the Baas and Dienskneg roles.
- **Keys**: T timer, N capture, 1 2 3 tick a chunk, M minimum day, [ ] previous/next day, Home today, V R Y the three
  views, ? the list. The mouse's sideways thumb wheel turns the days. In Logi Options+ the MX Master's buttons or Actions
  Ring can send these keys.

The planner is kept in the browser (`bybel-beplanner-v1`); the Bible's **Sync now** carries it in `bybel-notas.json`
(each record with the time it last changed; the later change wins), and **More → Save backup** makes a file of it.

## The library

`boeke.html` has its own bookshelves, reader and reading-time log, kept apart from the Bible and its register.
Only books that may be shared go in `data/library.json` and `data/books/` (public domain, or a licence that allows it,
like the Quakers' Catechism under CC BY-NC-ND).

### Adding your own books

Tap **Add books** and choose a file. Before a book goes on the shelf you can put its title, author, year and
shelf right. It is kept on that device only (add it again on each phone or computer), and your own books must not
be uploaded here.

| File | What happens |
|---|---|
| **PDF** (`.pdf`) with real text | Read on the device: chapters from the larger type, paragraphs rebuilt, page headers and page numbers left out, italics and footnotes kept, the first page as the cover. The first time, PDF.js (1.8 MB) is downloaded; after that it works offline. |
| **Scanned PDF** (pages that are pictures) | Turned away: there is no text in it to read. Have it read (OCR) and made into a book file in a chat, or save the recognised text as Markdown. |
| **ThML** (`.xml`) from the [Christian Classics Ethereal Library](https://www.ccel.org) | Read as the book is marked up: chapters from its titles, author and translator from its details, footnotes at the end of each chapter, Scripture references as links that open the Bible at that verse, poetry kept in lines; the title page and indexes left out. On a book's page at CCEL, download the **ThML** (XML) file. |
| **Markdown** (`.md`) | Your own text as a book, in the simple format below. |
| **Text** (`.txt`) | Plain paragraphs, one blank line between them. |
| **Book file** (`.json`) | A book already made for the library (for example converted in a chat). |

### Marking in a book

Select words in a book (drag with the mouse, or hold on a phone) and the same bar as in the Bible appears: six
highlight colours, six text colours and × to clear. Marks are kept on the device, with the book.

### Searching the books

The magnifying glass in the library's top bar (or Ctrl+F) searches the book you are reading, or all your books;
accents and capitals do not matter. Tap a hit to go there; the found words light up on the page.

### Bookmarks and shelves

The ribbon button in a book's top bar (or **B** on the keyboard) bookmarks the open pages, and a ribbon hangs from
the page; tap it again to take it away. The bookmarks are listed at the top of the book's contents (its title
button). On the bookshelf, small categories share a shelf, each with its name plate, until the shelf is full;
**Aa → Shelves → One per shelf** gives every category its own shelf again.

### Notes in a book

The notes button beside **Aa** opens a panel next to the book (from below on a phone). **Note on this page** starts
a note for the passage you are reading; it stays with that text on any screen, and all notes of a book are listed
to jump to.

### Library backup

In the library's settings (**Aa**): **Save library backup** makes one file with your own books, their notes and
marks, where you are in each book and your reading time. **Load library backup** on another device (or after a
reset) brings it all back. Keep the file private, since it holds your own books.

### Writing your own book

**New book** on the bookshelf asks for a title, author and shelf, and opens the book with the **Write** panel (the pen
in the top bar) beside it. A book is a list of pages, each written in Markdown (below); a chapter usually begins with
`# …`. **New page** adds one, ↑ ↓ move a page, × deletes it. As you type, the book beside the panel is set again, so the
page is its own preview, Bible links included. Notes and marks stay with their text when pages grow or move.
**Save as Markdown** exports the whole book as one `.md` file. The library backup keeps it too, with its notes and
marks; loading a backup on another device brings a book you write there up to date, and never replaces it with an
older copy.

### Writing a book in Markdown

Start from [`boek-sjabloon.md`](boek-sjabloon.md): a small example book with these instructions inside it.
Open it in any text editor, put your own text in, save it and add it with **Add books**.

```
---
title: The Title of the Book
author: The Author
year: 1660
shelf: Puritans
---

# Chapter I. Of Faith
## The First Doctrine

A paragraph. Lines written straight under each other
run on as one paragraph; a blank line starts the next.

*italic* or _italic_, **bold**

> A quotation, printed small.

- a list item
1. a numbered item

***
```

| You write | In the book |
|---|---|
| `#`, `##`, `###` | chapter, section, smaller heading (the highest level you use becomes the chapter) |
| a blank line | a new paragraph |
| `*words*` or `_words_` / `**words**` | italics / bold |
| `> words` | a quotation in small type |
| `- item`, `1. item` | list items |
| `***` on its own line | a break (* * *) |
| `[[Rom 8:28]]` | a Bible reference as a link: tap it and the Bible opens there |
| `[the love chapter](1 Kor 13)` | your own words as the link to a Bible passage |
| `<!-- a note -->` | a note to yourself, not shown in the book |

Bible references take book names in English or Afrikaans, in full or abbreviated (`Rom`, `Romeine`, `1 Kor`,
`1 Corinthians`, `Ps 23`, `Joh 3:16-18`); a reference to a whole chapter opens at its first verse.

The block between the two `---` lines is optional. `shelf` can be Puritans, Reformers, Confessions, Devotional,
Sermons, Church history or Other, in English or Afrikaans (Puriteine, Hervormers, Stigtelik, Preke …). Without it,
a single `#` heading on the first line is taken as the book's title.

## Put it online (GitHub Pages)

1. Upload all files and both folders to a public repository (**Add file → Upload files**; folders can be dragged in), then **Commit changes**.
2. **Settings → Pages**: source **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**.
3. After a minute or two the address shows at the top of that page, e.g. `https://yourname.github.io/bybel/`.

## Install on a phone

Open the address in Chrome, tap **⋮** and choose **Install app** or **Add to Home screen**
(iPhone: Safari → **Share → Add to Home Screen**). Open it once with signal; after that it works offline.

## Updating

- Program changes: upload the new `index.html` / `leesregister.html` / `beplanner.html`. Phones show "’n Nuwe weergawe is gereed · Herlaai".
- Texts never change in place: a corrected text gets a new name (`aov.v2.json`) and a new line in `data/catalog.json`.

## Your data

The translation is chosen with the button beside the book's name in the top bar (also the one beside it, for
reading two side by side). On a computer the top bar also has type size, light or dark, one or two columns,
cross-references and Strong's numbers, one tap each.

**Topics (Temas):** select words and tap the tag in the selection bar to add them to one or more topics (or type a new
one). A piece is kept either as these words in this translation (other translations count the whole verse), or by its
Strong's links (each translation with links shows its own words for the same Hebrew/Greek words, else the whole verse).
A verse in a topic has a gold dot after its number, with the number of topics when two or more; tap it to see them.
The Topics tab of the notes panel lists each topic's passages (Bible order, or as gathered) beside what you write about
it, and while a topic is open its words have a faint gold background on the page. "Put in a book" makes the topic a
chapter of one of your books in the library (or a new book) and keeps the two linked: putting it in again replaces that
chapter, or, if the chapter was changed in the book since, asks whether to replace it or add a new chapter. Topics are
kept with the notes (backup file and Google Drive; per topic the later change wins). The dots can be switched off in the
settings.

**Correcting the AOV text:** add the verse to build/aov_fixes.json (its row, the text as it reads and as it must read),
then make a new edition: build_data2.py writes aov.v2.json (the next correction: v3), fix_aov.py carries it into the
links (tags-aov.v4.json → v5), and the reader's TEXT_EDITS list gets the word edit fix_aov.py prints, so that marks,
link corrections and topic pieces in that verse move to the new word positions on each device, once. Point
data/catalog.json and sw.js at the new file names.

**Highlights:** the setting *Merkkleure* (Highlights) makes all highlight colours Light (as before), Medium or Strong.
**Selecting past the end of a page:** while selecting words (with the mouse button held, or a finger holding a selection
or dragging a handle), rest at the bottom of the last page on screen and the next pages turn after a moment; rest at the
top of the first page to turn back. The selection carries on. (Not side by side.)

**Confessions (library shelf "Confessions & Doctrine"):** nine books, built by build/confessions.py from the files in
sources/confessions/ (python3 build/confessions.py sources/confessions <app folder>; needs pip install pymupdf):
the Three Forms of Unity in Afrikaans (Nederlandse Geloofsbelydenis, Heidelbergse Kategismus, Dordtse Leerreëls; text
of the Gereformeerde Kerke in Suid-Afrika, with their footnoted proof texts) and in English (Belgic Confession and Canons
of Dort in the text of the Reformed (Dutch) Church in America, the Heidelberg Catechism in Schaff's English with the
Lord's Days added; Philip Schaff, Creeds of Christendom III, 1877, via CCEL; public domain), and the Westminster
Confession, Larger and Shorter Catechisms with proof texts (SWORD module "Westminster", reformed.org; public domain).
Every Bible reference is a link that opens the verse in the reader. The shelf stands in order of date.

**On the text (questions, notes and prayers):** select words and tap the note button in the colour bar (or **+ New** in
the tab **On text / By teks** of the notes panel). Choose **Question**, **Note** or **Prayer** on the card (it starts with
the kind used last); the selected words stand folded at the top of the card on one line, tap them to read them all. The
words are kept with it (translation, verses, first and last word). The tab filters by kind and by open or done; a
question is answered, a prayer is marked answered (with how God answered), a note just stays. Beside the verse number: ?
for an open question, a dot for a note, a small cross for an open prayer. Open prayers also show in the planner under
*Bid vandag*, answered ones in its *Ebenhaëser* journal. Questions from before keep working as questions.

**Rich text in the notes:** the typed part of a chapter note or a sermon can be bold, italic, in the six text colours of
the Bible, or highlighted (the bar under Type/Pen/Erase while typing). Pasted text comes in plain. **Undo** undoes the
last thing done, typed or drawn. A note keeps its plain text as well, for search and for older copies of the app.

**Notes on a phone:** the handle at the top of the notes sheet is larger, and the arrow beside the pin pulls the sheet up
nearly to the top (and down again). *Notes open (phone)* in the settings chooses how far the sheet opens: half, nearly
full, or as it was left.

**A glance at the plain translation:** where original words are shown in place of the translation's (Strong's,
*show here* / *always*), hold the right mouse button on the page, hold the **O** key, or rest two fingers on the page
(phone): the translation's own words show, faintly shaded, for as long as you hold; let go and the original words come
back. Nothing changes; the text may run a line or two differently on the page while you look.

**Copying a verse:** tap its small verse number (or the large chapter number, for verse 1). The verse is copied in the
translation it is printed in, beside it its reference in that translation's own book name and numbering and the
translation's name, e.g. "Johannes 3:16 (AOV)". Side by side, the number on each side copies that side's verse.

**Colouring the Hebrew and Greek:** in the translation menu, colour the original text by word type, by stem
(Hebrew: simple blue, intensive green, causative red; active dark, passive light, reflexive with a wavy line) or
voice (Greek), by tense or verb form, or by mood, and show small person-number labels above the verbs. The key
explains the colours; tap an entry to see only those words, or tap its colour to choose your own. The Hebrew Old
Testament works in every Heb/… text; the Greek New Testament in Heb/Byz and Heb/NA27.

The palette button in the top bar (on a phone too, whenever a Heb/… text is on the page) brings it back at once: if
nothing is coloured, it turns the colouring on in the way you used last and opens the key; otherwise it opens or
closes the key. The key has the ways of colouring at its top (Off, Word type, Stem / voice, Tense / form, Mood,
Person & number). On a keyboard, **K** turns the colouring off, and on again in the way used last.

**Reviewing the AOV links by Strong's number:** open *Review the AOV links by Strong's number* (in the AOV link tool,
in My words, or on an AOV word card: *All AOV links of this number*). Choose the Old or New Testament; its Strong's numbers are listed,
most to check first; per number you see the AOV forms linked to it (in the Old Testament a
word joined by maqqef counts per part) with the KJV's and BSB's renderings beside them,
and each link in its verse. ✓ confirms a link, ✗ unlinks it and shows the verse's Greek words to choose the right one;
"All right" and "All wrong" do this for a whole form. Hebrew or Greek words the BSB renders but no AOV word is linked to are
listed under the number too, to link by tapping the AOV word. What is confirmed or corrected is stored with the other
link corrections (and exported with them), so it is kept when the first draft is redone.

**Who sees the link tools:** the link tool ("Check link", "Check the links on these pages") and the review by
Strong's number appear only on a device that is connected to Google Drive and has synced with it at least once. The
app's Google project is in testing, so only accounts added as its testers can sign in: those are the people who help
fix the links. Everyone else sees the links and the notice that the mapping is in progress, but not the tools.
Disconnecting Google Drive hides the tools again on that device.
Link corrections and approved verses are part of the Google Drive sync (in bybel-notas.json): each correction and
approval carries the time it was last changed, removals included, and when two devices meet the later change wins.

Readings, notes, sermons and markings are saved only on the device where they are made.
Use **Stoor rugsteun** (leesregister), **Save notes backup** (reader) and **Save library backup** (library) to move them between devices.
**Google Drive (optional):** in the settings (**Aa**) of the Bible and of the library, **Connect Google Drive**, then
**Sync now** keeps a copy in your own Drive (folder "Bybel-app": `bybel-notas.json` with notes, sermons, marks,
palaces, questions and the reading register; `biblioteek.json` with the library). Sync merges both ways, the newer
version winning, so phone and computer agree after a sync. The app sees only the files it made (`drive.file`).
Homepage: [home.html](home.html) · privacy policy: [privacy.html](privacy.html) · terms of service: [terms.html](terms.html).

On a phone, **Share backup** sends a backup through the phone's share sheet, straight into Google Drive for instance;
**Load** can open it from Drive again.

Hebrew: Westminster Leningrad Codex via the Open Scriptures Hebrew Bible (public domain text). Greek: Scrivener 1894 Textus Receptus (public domain), and the SBL Greek New Testament, © 2010 Society of Biblical Literature and Logos Bible Software (CC BY 4.0).
Strong's numbers in the KJV: CrossWire KJV module (general public licence). Strong's dictionary: Open Scriptures (CC BY-SA). Hebrew parsing: Open Scriptures Hebrew Bible (CC BY 4.0). Greek words, parsing and short definitions: BSB interlinear tables (Berean, public domain).
Hebrew verse mapping: TVTMS, STEPBible / Tyndale House (CC BY 4.0). Noto Serif Hebrew and Greek, SIL Open Font License.
Text: AOV, KJV, BSB and the Treasury of Scripture Knowledge cross-references from CrossReferences.org
(cross-references CC BY 4.0). Source Serif 4 © Adobe, SIL Open Font License.

Greek texts compared (tekste.html, data/nt-compare.v3.json): Textus Receptus, Scrivener 1894 (public domain);
Byzantine Textform, M. A. Robinson & W. G. Pierpont (CrossWire module "Byz", CC BY-NC-SA 4.0); Nestle 1904
(CrossWire module "Nestle1904", public domain); Westcott & Hort 1881 with the NA27/UBS4 readings (CrossWire module
"WHNU", CC BY-NC-SA 4.0); SBL Greek New Testament, © 2010 Society of Biblical Literature and Logos Bible Software
(CC BY 4.0). The comparison data is shared under CC BY-NC-SA 4.0, as the Byz and WHNU modules require.
Heb/Byz and Heb/NA27 (data/byz.v2.json, data/na.v2.json): the Byzantine Textform (Robinson & Pierpont) and the
NA27/UBS4 readings from the CrossWire modules "Byz" and "WHNU", with their Strong's numbers and Robinson parsing,
CC BY-NC-SA 4.0; the Hebrew Old Testament as in Heb/TR.
PDF import in the library: PDF.js 4.10.38 (vendor/pdfjs), Mozilla Foundation, Apache License 2.0 (vendor/pdfjs/LICENSE).
