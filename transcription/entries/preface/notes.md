# Notes: Preface (printed pp. vii–ix, PDF 11–13)

## What was done
- Pass 1: read PDF 11–13 with the OCR text beside them and wrote `manifest.md`.
- Pass 2: wrote `source/entries/preface.ptx` from the OCR, checking it against the page images line by line, with zooms on the footnotes (PDF 11, 12), the date range and the signature block (PDF 13), and "coincides / coordinate" (PDF 12).
- Pass 3: `./scan validate` reports the whole book clean, and every reference has its target.

The entry has no mathematics and no displays (0 on each page, 0 in the file). It adds no macros and no figures.

## OCR errors corrected (checked on the image)
- PDF 11: "ready?" is "ready†" (footnote mark); "about." has no full stop (the "." is a speck at the line end); "fore-/shadows" is joined as "foreshadows".
- PDF 12: "T have" is "I have"; "comparisont" is "comparison†"; "coicides" is "coincides" (the page prints it correctly); "cyclones f." is "cyclones‡."; "p. 807" is "p. 307" (zoomed); "Proc, Phys." is "Proc. Phys."; "t Q. J. R. Met," is "‡ Q. J. R. Met."; a stray ";" at the end of "across it." is a speck.
- PDF 13: "Ch. EX" is "Ch. IX"; "Lonpon" is small-capital "London"; "arith-/metical" and "publica-/tion" are joined.

## Judgments for the reviewer
- PDF 11, 13: The pencil mark at the top left of PDF 11 and the library accession stamp "498245" below its footnotes are not part of the book, so they are left out (there is a comment in the file). A pencil underline under "excrescences" on PDF 13 is a reader's mark and is ignored.
- PDF 13: "1916—1918" is printed with a long dash, and is kept as `<mdash/>` as printed rather than changed to an en dash.
- PDF 13: "re-discovered" is hyphenated mid-line, so the hyphen is kept.
- PDF 13: The signature block is three plain paragraphs: "L. F. R." (flush right on the page), "London" (small capitals, set in ordinary case) and "1921 *Oct.* 10" (with "Oct." italic as printed). A speck before "1921" is not transcribed. PreTeXt cannot right-align text inside a preface, so the layout is not kept (there is a comment in the file).
- Italic titles are marked `pubtitle`: *Index of Weather Maps*, *Nautical Almanac*, *Statics and Kinematics*, *Meteor. Office Geophysical Memoir*, and the journal names in the footnotes. In the footnote on PDF 12, "A" after *Phil. Trans.* is roman on the page and is kept outside the `pubtitle`.
- The drop-cap "T" of "The" (PDF 11) and small capitals "HE" are typography, so the word is written "The".
- Cross-references: "Ch. VII" → `ch7`, "Ch. IX" → `ch9`, "Ch. 11/2" → `ch11-sec-2` (the section that ch11 renumbers 11.3), and "frontispiece" → the entry `frontispiece`. All are `text="custom"` with the printed words.

## Renumbered divisions
None.

## Conventions to add
- An em dash printed between years ("1916—1918") is kept as `<mdash/>` (suggested; a reviewer may prefer `<ndash/>` for ranges throughout the book).

## Unreadable / looks wrong in the original
Nothing.
