# Notes: ch1, Chapter I, Summary (pp. 1-3, PDF 19-21)

## What was done
- Read PDF 19-21 (page images and OCR); zoomed the heat equation (PDF 19), the
  difference operator δ (PDF 20, at 600 dpi), the date line (PDF 20) and the closing
  references (PDF 21).
- Wrote `source/entries/ch1.ptx`: 15 paragraphs, 1 footnote, 2 lists, no displays (none on
  any of the three pages), no figures. Page comments for pp. 1, 2, 3.
- Checked the errata (PDF 16) and additional errata (PDF 17): none concern pp. 1-3.
- `./scan validate`: clean; every reference has its target.

## OCR errors corrected from the image (not misprints)
"up toa" → "up to a" (PDF 19); "5¢", "28¢", "38¢" → δt, 2δt, 3δt (PDF 19); "8" → δ (PDF 20);
"Jattice" → "lattice" (PDF 20); "astone" → "a stone", "these-problems" → "these problems",
"division (1)" → "division (i)", "Vol. xxx." → "Vol. XXXI." (PDF 21).

## Judgments for the reviewer
- **δ glyph** (PDF 20, "finite difference operator δ"; PDF 19, δt): printed in the old form
  with a hooked/curled top; written `\delta`, per the conventions' ∂/δ/d rule.
- **Chapter references** "Ch. 2" … "Ch. 12" (PDF 19-20): `xref` to the chapter ids with
  `text="custom"` and the printed words, so the page's "Ch. N" is kept.
- **"See Ch. 4/2, Ch. 4/4"** (PDF 20): ch4 is not yet transcribed; written as printed with
  `<!-- XREF: ch4, 4/2 -->` and `<!-- XREF: ch4, 4/4 -->` (sections 4/2 and 4/4 of Ch. 4).
- **Lists** (i)/(ii) and (a)/(b) (PDF 21): printed as separate indented paragraphs beginning
  with the labels; set as `ol` with markers "(i)" and "(a)" inside the introducing paragraph.
  "division (i)" is an `xref` to item (i).
- **Article titles in prose** (PDF 21): `articletitle`, with the comma that the page prints
  inside the quotation marks kept inside the element; PreTeXt supplies the quotation marks.
  Journal names (Phil. Trans., Proc. Lond. Math. Soc.) are `pubtitle`; the "A" after
  Phil. Trans. is roman on the page and left outside.
- **Small capitals**: "Finite" (PDF 19, chapter opening) in ordinary case; "G.M.T." (PDF 20)
  and the volume numeral "XXXI." (PDF 21), printed in small capitals, are written as capitals.
- **Raised decimal point**: none occurs in this entry.
- The extra vertical space before "Whilst dealing with the general subject…" (PDF 21) has
  no heading; kept as an ordinary paragraph.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- Chapter cross-references printed "Ch. N" are `<xref ref="chN" text="custom">Ch. N</xref>`.
- Words in small capitals that are abbreviations or Roman numerals (G.M.T., Vol. XXXI.) are
  written in capitals.
