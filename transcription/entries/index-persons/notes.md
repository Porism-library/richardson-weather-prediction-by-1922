# Notes: Index of persons (index-persons)

PDF 248-249 (printed pp. 230-231). Written to `source/entries/index-persons.ptx`.
`./scan validate`: clean; every reference has its target. No macros added, no figures.

## What was done

- Text from `./scan pagetext 248 249`. Every line checked against 300-dpi zooms of both
  columns of both pages; doubtful marks at 600 dpi.
- Headnote "The numbers refer to the pages" (italic) set as `<em>` in a paragraph.
- Each letter group (blank line between them on the page) is one `<ul marker="">` in its own
  `p`, one `li` per name. The two-column layout is not reproduced; the order is the printed
  alphabetical order (left column down, then right column).
- Page comments: `<!-- page 230 (PDF 248) -->` at the start; `<!-- page 231 (PDF 249) -->`
  between Lindemann and Lindholm (inside the L list).
- Stopped before "INDEX OF SUBSIDIARY SUBJECTS" (PDF 249), which belongs to `index-subjects`.

## Judgments for the reviewer

- **Page locators are plain text, not `xref`s** (PDF 248-249). The rule for page references
  ("see p. 18 above") would make some 480 locators into links or XREF comments pointing into
  every entry of the book. In an index every number is a page reference, and the printed page
  numbers survive in each entry's page comments. A reviewer may decide the book should link
  them later, by script.
- **Blank initials.** Ten names print a blank space followed by a full stop where the initials
  are unknown: Beaufort, Briggs, Egnell, Heinrich, Koref, Ladenburg, Lehman (PDF 248); Solberg,
  Stevenson (PDF 249). Kept as "Name,   ., page". HTML and LaTeX collapse the spaces to one.
- **Specks not transcribed:** a mark before "48" in Fowle's entry (PDF 248, "47,'48" in the
  OCR) and after "Sheppard," (PDF 249), both too high to be commas; a dot after "T. B" in
  Franklin's entry is the initial's full stop. A comment in the source marks the first two.
- **Bjerknes, V.** (PDF 248): the 2 of "24" is worn; read as 24.
- **von Hann** continuation "110, 170, 186" (PDF 248): commas faint at 150 dpi, confirmed at
  600 dpi.
- d'Alembert written with the keyboard apostrophe (U+0027), as PreTeXt's validation asks.

## OCR errors corrected (not the printer's)

"Akerblom" → Åkerblom, "Angstrom" → Ångström, "Homeén" → Homén, "Kriimmel" → Krümmel,
"Sandstriém" → Sandström, "Tagrange" → Lagrange, "Tove" → Love, "FEgnell" → Egnell,
"Dines, J. 8." → J. S., "Laplace, P. 8" → P. S., "Whipple, R. 8." → R. S.,
"Lempfert, R. G. IX." → R. G. K., "Douglas, C, K. M." → C. K. M., "12)" → 121 (Dines, W. H.).

## Looks wrong in the original (kept as printed)

- "Regers, J., 87" (PDF 249): the page prints "Regers" (600-dpi zoom); perhaps for Rogers.

## Renumbered divisions

None.

## Conventions to add

- Index entries: one unmarked `ul` per letter group, page locators as plain text (if the
  reviewers adopt it for `index-subjects` too).
