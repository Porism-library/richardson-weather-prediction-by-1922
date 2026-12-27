# Notes: Chapter V, Finding the vertical velocity (ch5)

Printed pages 115-124, PDF 133-142, from the chapter heading to the foot of PDF 142 (Chapter VI
begins on PDF 143). Prose from the OCR checked against the page images; all mathematics read
from the images, at 216-300 dpi zooms (600 dpi for eq. (9) of 5/4). `./scan validate`: clean,
every reference has its target.

Counts: 7 sections, 7 titled `paragraphs`, 46 displays (all multi-line displays have one number on
the last line), 7 footnotes, 1 figure, 1 table. Displays per page checked against the scan:
PDF 134: 5, 135: 6, 136: 7, 137: 3, 138: 6, 139: 5, 140: 1, 141: 7, 142: 3.

## Structure
- Ch. 5/0 to 5/6 are `section`s ch5-sec-0 ... ch5-sec-6 (see "Renumbered divisions").
- The run-in heads in bold sans serif ("Case (i)." ... "Case (ivA).", and the two in 5/6) are
  titled `paragraphs`. The italic statement after each Case head is its own first paragraph in
  `<em>`, with the mathematics inside it left outside `em` (PDF 137, 138).
- Case (ivA) is a `paragraphs` of its own after Case (iv) (paragraphs cannot nest); the rest of
  5/4 to the end of the section (table, figure, eqs (4)-(10)) sits in Case (ivA), where the
  argument belongs.
- Table (PDF 139): bare `tabular`, no number or title as printed; the double vertical rule
  between its halves is a `major` rule. The small-type note below it is a plain paragraph.
- Figure (PDF 140): cropped, unnumbered in the original; PreTeXt numbers it. The caption is the
  printed one; the axis label "1/A × (vertical velocity), where A is defined by (2)" is kept in
  the image.

## Equation numbers
Book numbering (number="yes", PreTeXt gives 5.1, 5.2, ...). The printed numbering restarts in
5/4 (twice: case (ii) and case (iv)) and in 5/5; each display has an `Original` comment with
its printed number and place. References "(n)" are default `xref`s; "Ch. 5/2 # 18" is an `xref`
to ch5-eq-18 with the printed words as custom text; "(No. 12 below)" links "12".
- PDF 136: one line labelled "(16), (17)" gets one PreTeXt number (ch5-eq-16-17). No reference
  to (16) or (17) is made in the chapter.
- PDF 136: (13) and (14) are lines of words with equation numbers; set as numbered displays
  with `\text`.

## Renumbered divisions
| printed | PreTeXt | xml:id |
|---|---|---|
| Ch. 5/0 | Section 5.1 | ch5-sec-0 |
| Ch. 5/1 | Section 5.2 | ch5-sec-1 |
| Ch. 5/2 | Section 5.3 | ch5-sec-2 |
| Ch. 5/3 | Section 5.4 | ch5-sec-3 |
| Ch. 5/4 | Section 5.5 | ch5-sec-4 |
| Ch. 5/5 | Section 5.6 | ch5-sec-5 |
| Ch. 5/6 | Section 5.7 | ch5-sec-6 |
Ids for the printed equations of Ch. 5, for other chapters' references such as "Ch. 5/2 # 18":
ch5-eq-1 ... ch5-eq-19 (5/1-5/3), ch5-eq-4-ii-n, ch5-eq-4-iv-n (5/4), ch5-eq-5-n (5/5).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 137, Case (ii): "Dσ = (1/θ) γ^p Dθ": the p of γ is printed as a superscript (elsewhere γ_p).
- PDF 137, Case (ii) eq (2): ∂v_H/∂h = (1/θ)(Dθ/D): denominator "D" without t (the check
  on PDF 138 has Dθ/Dt).
- PDF 139, eq (7) of 5/4: the integral has no dh.
- PDF 140, eq (9) of 5/4: second line begins ∫_{ρ_G}^{ρ} d(1/ρ), limits read as ρ (round, no
  serif, at 600 dpi) and no factor before d(1/ρ).
- PDF 139: the table's integral runs from 0 to h, the text's (6) from h_G to h. As printed.

## Judgments for the reviewer
- **Multiplication dots** (PDF 134-142): the page sets a dot between factors ("α_μ . dμ",
  "g . div_EN m . dh", "γ_p . p"); all written `\cdot`.
- **m and v after div_EN** (PDF 134-142) are printed in light italic here, not Clarendon, so
  `m`, `v` (not `\mathbf`). Ch. 10's entry writes `\mathbf{m}` where its page prints bold.
- **μ** (water per mass) is clearly Greek mu; the conventions do not list it.
- **p / ρ** subscripts of α in eq (6), (10), (11), (12), (15), (16)-(17) read at zoom by the
  serif of the descender; they agree with the derivation (α_p ∂p/∂t is the remaining term).
- **v / υ**: every v here is velocity (v_H, v_E, v_N, γ_v), so Latin v.
- **Raised decimal point** (table, note, PDF 139): written "20·5", "1/1·405" in text, as the
  conventions (not yet settled) give.
- **Hyphenation**: "time-rate" (PDF 135, broken at line end "time-/rate") kept hyphenated as a
  compound; not printed elsewhere in the entry. "moisture-containing" (PDF 139) is hyphenated
  mid-line. Other line-end breaks joined.
- **Ellipses** in the two quoted titles of the footnotes on PDF 133 are `<ellipsis/>`; "Spezial
  II." has II in small capitals, written plain.
- **Speck** in eq (4) of 5/5 (PDF 141): a dot under the e of ∂p/∂e in the second line; not a
  sign, left out.
- "Now" before eq (1) of 5/5 and "where" before eq (8) of 5/5 stand on the display's line at the
  left margin; they are written as words of the paragraph before the display.
- "1910 May 20 d" (PDF 133) kept with a space as printed.

## Conventions to add
- Multiplication dot between factors: `\cdot`.
- μ (water per mass): `\mu`.
- div_EN: `\operatorname{div}_{EN}`, followed by light italic m or v where so printed.

## References to other entries
XREF comments: Ch. 4/6, 4/9/6, 4/7, 4/8, 4/5/2 # 1, 4/3 # 5, 4/2 # 2, 4/5/1 (twice, one in a
footnote), 4/5/1 # 11, 12, 4/10 (twice); Ch. 6/6. Whole-chapter references Ch. 8, Ch. 9 are
`xref`s to ch8, ch9.
