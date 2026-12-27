# Notes: Ch. IX, An example worked on computing forms (PDF 199–231)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the survey and finished entries (ch2, ch5, ch11, ch12) for house style.
- Prose (PDF 199–205, 229–231) from the OCR, checked line by line against the page images; mathematics from zooms.
- The 23 computing-form pages (PDF 206–228), whose OCR is useless because they are set sideways, were read entirely from zooms (most at 270–300 dpi, doubtful glyphs at 600–900 dpi) and transcribed as `table`/`tabular`.
- The map (PDF 202) is cropped as `assets/ch9-figure-1.{pdf,svg}`; not redrawn.
- `./scan validate`: clean; every reference has its target.

## How the forms are laid out (reviewer please check the approach)

- Each form is one `table` titled "Computing Form P I. …" (the printed heading). Numerals are written "P I", "M IV" in ordinary capitals (printed in small capitals).
- The location/time line and any equation printed above the frame are the first row(s) of the table, spanning all columns.
- Where a form staggers values half a row (values at the levels h_0, h_2, … against values for the strata between them), the levels and the strata are alternate rows: a level row, then a stratum row.
- Footnotes printed under a form are a final spanning row of its table, not `fn`.
- Cells printed across both columns of a +/− pair (Forms P XVII, M III, M IV) are one cell with colspan 2. PreTeXt has no row-spanning cell, so a label printed once beside several rows (e.g. "Trial Resistances above h_A", "Trial values at θ_A = θ'", "Omitted pending investigation") is put in the first of those rows, with a comment.
- Units and powers of ten printed at the right end of a row label (Forms P VII–P X) are kept at the end of the label.
- Form M II (PDF 226) is a free arrangement of working and a 3-square plan. It is approximated as a 5-column table; the order within each half is kept, but the exact line-for-line pairing of the two halves cannot be. A comment says so.
- The entries are in italic on the original; they are set upright here.

## Things that look wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 206, Form P I: g in the top row printed "975?" (with a question mark and no decimal point).
- PDF 229, summary: ΔM_N20 printed −337, but Form M IV (PDF 228) prints −387 × 10³ for the same quantity (both read at 600–800 dpi). The other nine values agree with the forms.
- PDF 231: table heading "1917 May 20^d 7^h", though the example is of 1910.
- PDF 215, Form P X: no full stop after "Computing Form P x" in the title.
- PDF 215, Form P X: in ∂(?'Ξ')/∂θ' the sign is the loop sign of the emissivity (as in the row above), not the horned Coptic he of Form P IX's −he'Ξ' row. Kept as printed (\interfaceemissivity).
- PDF 222, Form P XVII equation: both vertical-flux terms have μ_8 (μ_8 m_H8* − μ_8 m_H6), read at 900 dpi.
- PDF 216, Form P XI footnote †: "α_μ d_μ", μ set low like a subscript after d.
- PDF 216: "−608·", PDF 225: "−214·", "+13·", "+1190·", "−140·" each printed with a point after the figures.
- PDF 212, Form P VII last row: unit "grm cm^{-1}".
- PDF 230/231: footnote mark ‡ printed twice (after "Bayreuth" and after "Hohenpeissberg") with one footnote; the note is attached to Bayreuth and the second mark is recorded in a comment.

## Faint or broken marks (kept at their sensible reading, with a comment)

PDF 200 speck after "18·1 kilometres."; PDF 201 broken θ in ∂θ/∂e and a speck in "+2" (Vienna row); PDF 206 speck before 212; PDF 207 speck under 2·870; PDF 209 faint point in 0·122; PDF 210 speck after 70; PDF 211 specks near +121, +61, 510, +33; PDF 213 lost point in "0 785"; PDF 212 speck before 1·04; PDF 227 lost points in "31 3", "+8 3"; PDF 228 lost point in "+15 6", faint point in 1·7, specks over 24·1 and +63; PDF 219 faint first point in +0·00008; PDF 203 damaged c of "column".

## Judgments a reviewer should check

1. **PDF 211, Form P VI heading:** Σ𝓔_8 = (1 − η̄) Σ𝓔_{ϖ8} + η̄Ↄθ⁴. The script capital after Σ is written \mathcal{E}; the subscript before the 8 is read as ϖ (varpi) even at 900 dpi it is only a small round glyph. Flagged.
2. **PDF 222 and PDF 225, height label h_6:** printed with a worn subscript that at first sight looks like h_8 (P XVII third label; M I fourth label). At 600 dpi it has the hooked top of a 6, unlike the clean 8 next to it, and the sequence requires h_6. Transcribed h_6 with a comment.
3. **PDF 225, Form M I equation:** the small subscripts 6/8 in −∂M_{E86}/∂t = ξ_6/g(∂v_E/∂p)_6 − ξ_8/g(∂v_E/∂p)_8 are worn; read by the faint hooks. Flagged.
4. **PDF 218, Form P XIII footnote:** "−m_{G8}" read at 800 dpi.
5. **PDF 208, Form P III column heading:** the sign is Coptic mi (ⲙ), matched against Ch. 12/2 (PDF 245). Likewise ϣ in Forms P VII, P XVIII, P XIX; ϫ in P XVIII, P XIX; he (ϩ) in P VIII–P X; dalda in P VIII, P X; Ↄ and Λ in P VI, P VIII–P X; the hooked F in P VII, P XVIII, P XIX; Υ, Φ in P XIV; the curled Ψ in P XVIII, P XIX. All flagged per conventions.md (not settled).
6. **PDF 228, Form M IV:** the assignment of each value to its row and to the + or − column was checked by the printed sums for every stratum (all agree), and the tan/viscosity rows of the lowest strata by a 450 dpi zoom.
7. **PDF 203, Table of initial distribution:** the chessboard is a 6-column table; each square's lines are cell `line`s in printed order; where a P square prints θ_1 and the W's half a line lower at the right, they are given as the next line. "1000 ×" heads printed over two columns of an M square are given once per line pair.
8. **Bold run-in heads** in Ch. 9/1 and 9/2 ("The initial pressures", "The units", …) are `alert` (printed in Clarendon).
9. **Ditto marks** ",," are typed as ",," (PreTeXt's `ditto` is not allowed inside a `line`; PDF 203, PDF 213, PDF 214, PDF 215).
10. **Raised decimal point:** kept as · throughout (8{\cdot}41 in math), per conventions.md (not settled); one FLAG comment at the first table covers the whole chapter.
11. **"Form P XVII"** is cited by the summary (PDF 229); the survey's note says the forms run to P XVI, but the chapter prints P XVII–P XIX too (PDF 222–224).
12. The Additional errata slip (PDF 17) asks for a change "on the computing form P xiv on page 201"; Form P XIV is transcribed as printed, with a comment.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Ch. 9/0 | 9.1 | ch9-sec-0 |
| Ch. 9/1 | 9.2 | ch9-sec-1 |
| Ch. 9/2 | 9.3 | ch9-sec-2 |
| Ch. 9/3 | 9.4 | ch9-sec-3 |

Other entries citing "Ch. 9/1", "Ch. 9/3", "Form P XIII" etc. can link to these ids and to `ch9-form-P1` … `ch9-form-P19`, `ch9-form-M1` … `ch9-form-M4`; the map on p. 184 is `ch9-figure-map`, the Table of Initial Distribution (p. 185) is `ch9-table-initial`.

## Conventions to add

- Computing forms: numerals written in ordinary capitals ("P XIII"), the form a `table` with the printed heading as title; staggered level/stratum values as alternate rows (see above).
- Ditto marks ",," typed literally where `ditto` is not allowed.
- Degree signs and multiplication signs in text as `<degree/>` and `<times/>` (validation warns on the Unicode characters).

## Not done

No HTML/PDF build (left to the worker and reviewer). The widest forms (13–17 columns) will certainly overflow the printed page; a landscape or smaller-type setting is a build decision.
