# Notes: Index of subsidiary subjects (index-subjects)

Printed pp. 231–236, PDF 249–254, in `source/entries/index-subjects.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 249 254`) and the page images; manifest in
  `manifest.md`.
- Pass 2: transcribed every line from the OCR, checked against zooms of each half page
  (243 dpi), with 600 dpi or higher zooms of the doubtful places listed below. OCR errors
  corrected from the image, e.g. "Mie arn." → "absorption" (PDF 250), "Kddy-viscosity" →
  "Eddy-viscosity" (PDF 251), "Tonisation" → "Ionisation" (PDF 252), "41." → "41"
  (Characteristic equation, PDF 250), "'20" → "20" (Conventional strata, PDF 250),
  "e¢ seq."/"et seg." → *et seq.* throughout.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Begins at the heading "INDEX OF SUBSIDIARY SUBJECTS" on PDF 249 (the Index of persons
  above it is left out); ends at the foot of PDF 254 (no next entry). Running heads, page
  numbers and the signature mark "R." with "30" at the foot of PDF 251 left out.
- No mathematics, displays, footnotes, figures or macros; nothing added to `main.ptx`.

## Judgments for the reviewer

1. **Markup of the index (all pages).** The original sets each sub-heading on its own
   line, indented under the word of the line above that it qualifies, and uses a dash (—)
   to repeat a word or phrase of the line above. PreTeXt cannot align a line under a
   word, so: each printed line is one `li`; a heading line is a top-level item; the lines
   that hang from it are a nested `ul`; a line that hangs from a sub-heading line (indented
   beyond it, its dashes repeating that sub-heading's words) is nested one level further
   (Cloud/particles; Continuity/of mass, of mass of water substance; Entropy/-per-mass;
   Heat/motion of; Potential-density/-function, -temperature; Radiation/long-wave, solar;
   Surface-friction/-temperature; Water/-substance, -vapour). Lines whose dashes repeat
   words of the heading line itself (Absorptivity "— — in stratosphere", Adiabatic
   expansion "— and clouds", Evaporation "— soil", Thermal capacity "— of sea",
   Potential-density "— in sea", Potential-temperature on PDF 253, Correlation) are at the
   first level. All dashes are kept as printed (`<mdash/>`), as many as the page shows.
   All lists are `ul marker=""` (no bullet); each letter group is its own list, as the
   blank lines in the original separate them. A comment at the head of the file says this.
   An item that has a nested list holds its text and the nested list together in one `p`
   (`<li><p>text <ul>…</ul></p></li>`); otherwise PreTeXt drops the text and the web build
   fails. (Fixed after the first check; the words are unchanged.)
2. **Page numbers are not linked.** The index's locators are page numbers of the
   original; they are kept as printed text, not as `xref`s or `XREF` comments (several
   hundred locators, most into entries not yet transcribed, and an index's locator names
   no single target). If the book wants them linked, that is a later, scripted job.
3. **"p. xi"** in the note under the title points to the table of contents (PDF 15),
   which is not an entry of this book; written as printed with
   `<!-- XREF: the table of contents, p. xi (PDF 15); not an entry of this book -->`.
4. **Continued heading at a page turn.** PDF 253 begins by repeating
   "Potential-temperature, versus entropy-per-mass, …" from the foot of PDF 252, and PDF
   254 begins "Stratosphere, horizontal temperature gradients, …" after "Stratosphere, 125,
   …" at the foot of PDF 253. Both are transcribed as printed, as separate top-level
   items.
5. **Run-over line.** "Statistical facts, …" (PDF 253) runs over to a second line
   ("171, 178, …"); one item.
6. **Printer's imprint** (PDF 254, foot): "PRINTED IN ENGLAND BY J. R. PEACE, M.A., / AT
   THE CAMBRIDGE UNIVERSITY PRESS", in small capitals, kept as a final paragraph in
   ordinary case with a comment. A reviewer may prefer to drop it as not part of the
   index. The second initial reads R on the scan at 1200 dpi (its leg matches the R of
   UNIVERSITY; the B of BY is closed), and the OCR also reads R; kept as "J. R." (the
   Cambridge printer of the time is usually given as J. B. Peace, so this may be a worn B,
   but the page shows R).
7. **Quotation marks** are `<q>`; where the comma stands inside the closing mark
   ("“Horizontal,” defined", "“pressure of,” 97", "“Parcel of Radiation,” 50",
   "“Polar-front,” 43", "“Pressure of heterogeneity,” 97", "“Reststrahlen,” 46",
   "“Secondary-cyclones,”") it is kept inside the `q`. "Austausch" and "Reststrahlen" are
   upright on the page, so not `<em>`.
8. **Italic** words: *et seq.*, *see*, *see also*, *see especially*, and the whole note
   under the title (the parentheses are upright).
9. "Radiation - equilibrium" (PDF 253) is printed with a widely spaced hyphen; written
   "Radiation-equilibrium". "189 ;" (Entropy derivatives, PDF 251): the space before the
   semicolon is typography, written "189;".

## Faint marks (kept at their sensible reading, commented in the source)

- PDF 253, Sea, "and radiation, 57, 106 ." — a small dot set off by a space after 106; a
  stray mark, not transcribed.
- PDF 253, Pressure, "in water in soil, 107, 108, 109, 227" — a faint stroke well to the
  right (the OCR's "—") is a mark on the page, not a dash.
- PDF 251, Heat, a dot above the 1 of "180" — a speck.
- PDF 251, marks under "69, 158" (Entropy -per-mass, versus potential temperature) — specks.

## What looks wrong in the original (kept as printed)

- PDF 253, Sea: "thermal bouudary condition" (an n printed as u), confirmed at 600 dpi;
  the same words under Soil (PDF 253) and Vegetation (PDF 254) print "boundary".

## Renumbered divisions

None.

## Conventions to add

- An index is a nested `ul marker=""` per letter group, one `li` per printed line, with
  the original's ditto dashes kept as `<mdash/>`; its page-number locators stay plain text
  (judgments 1 and 2). An item with a sub-list is `<li><p>text <ul>…</ul></p></li>`.
  The Index of persons may want the same.
