# Notes: ch2, Chapter II, Introductory example (PDF 22-33, printed pp. 4-15)

## What was done

- Pass 1: read all twelve page images with the OCR text; manifest in `manifest.md`.
- Pass 2: whole chapter in `source/entries/ch2.ptx`. Prose from the OCR checked line by line
  against the images; every formula, and every number in the tables, read from 300-dpi zooms
  (the two sideways tables on PDF 26 and 29 read rotated, block by block).
- Fig. 1 cropped (`./scan crop 24 108 273 304 304 1`); not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`.

Display count per page (original = file): PDF 22: 4; 24: 1; 25: 7; 27: 3 (+ the computation
tabular); 30: 2; 31: 1; 33: 2.

## Checks made on the numbers

- PDF 26, auxiliary columns: 2700g/δe = (g/H′) × 2700H′/δe holds in every row to the printed
  digits (e.g. 6·4: 74·17322 × 1·06413 = 7·89300 × 10, printed 7·892998 × 10⁻²). The note's
  62·1 and 0·06608250 agree with δn = 4 × 10⁷ cm.
- The worked examples in the text agree with the table: M_N = 827578·6 and the increase
  +110·1 at −3δλ, 6·4; Δp_G −3744·11 and −7452·17 either side; at −3δλ, 6·2 the sum
  −30380·1 × 7·524293 × 10⁻² = 2285·89, printed in the table as (2285·89).
- PDF 29: the coefficient of 1 in M_E, cos 2ϕ + (cos ϕ)², equals ½ + 3⁄2 cos 2ϕ of equation (5).

## Judgments for the reviewer

1. **Placement of the sideways pages** (PDF 26 = p. 8, PDF 29 = p. 11). They are full pages
   with no printed page number. The PDF 26 table is put before the paragraph "Next, as to the
   pressure changes ...", which begins at the foot of p. 7 and runs on to p. 9. The PDF 29 table
   is put after the PDF 28 table, before p. 12. Page comments mark both.
2. **Table titles supplied.** PreTeXt's `table` needs a title. PDF 26 and PDF 29 print no
   caption, so the titles "Initial distribution and auxiliary functions of latitude" and
   "Expansions of M_E, M_N and p_G in powers of t" are made up from their column headings (a
   comment in the file says so). The first table on PDF 31 has no caption either; its title,
   "At longitude 0; latitude 5·8×10⁸ cm north of equator", is taken from the sentence before
   it, to match the two italic captions on PDF 32. The PDF 28 and PDF 32 titles are the printed
   captions. The PDF 27 computation is a bare `tabular`.
3. **Equation (3a)** is the second line of the display that holds (3) (PDF 22). The standing
   rule says a multi-line display with a hand label has no numbered lines, so (3) and (3a) are
   two `md`s, and (3a) begins with "=". (3a) is `\tag{3a}`; the others get PreTeXt's numbers
   2.1-2.10. References to them are `xref text="global"`; the reference to (3a) is custom
   text "(3a)".
4. **"Coeff. 0"** (PDF 29, the first column heading of the sideways table). At 600 dpi the last
   character is a round glyph the height of a figure, not an "of". It is kept as printed;
   it probably stands for "Coeff. of" (compare "Coefficient of" on PDF 31-32). A reviewer
   should decide.
5. **TABLES OF EXPANSIONS heading** (PDF 31) is a `paragraphs` with that title, holding its
   small-capital subheading as a plain paragraph and the three tables and notes of PDF 31-32.
   Small capitals and full capitals are set in ordinary case.
6. **Rowspan headings.** "Coefficient of" (PDF 31-32) and "Distance north of equator centim
   10⁸ ×" (PDF 26) span two heading rows in print. PreTeXt has no rowspan, so each is in one row
   with an empty cell beside it.
7. **Ditto marks** ",," in the worked arithmetic (PDF 25, 27) are written `\text{,,}`. The
   rule printed under −7452·17 is `\underline`, and the rule above the Sum (PDF 27) is a
   cell border.
8. **Product dot.** The baseline full stop used as a multiplication point ("2ω sin ϕ . M_N",
   "cos λ . sin ϕ") is written `\,.\,`, as printed.
9. **Page references:** "see page 13" (note to the PDF 26 table) → `xref` to the paragraph
   with the constants (`ch2-p-constants`). "(p. 11)" → `xref` to `ch2-table-expansions`.
   "Chapter II" in the Fig. 1 caption → `xref` to `ch2`. "Ch. 6", "Ch. 7" → `xref` to `ch6`, `ch7`.
10. "Manual of Meteorology, iv, Ch. 9" (PDF 28): the small-capital volume numeral is written
    "IV".
11. Jeffreys' "his equation (9) from his (6)" (PDF 28) refers to Jeffreys' paper and is plain
    text.

## As printed (kept), possibly misprints

- PDF 24, Fig. 1 caption: "distribntion", and "sin *l*" (an italic l, not λ). Confirmed at zoom.
- PDF 26: three increases printed without a sign: (2285·89) at −3δλ, 6·2; (2308·14) at δλ,
  6·2; (2815·24) at 0, 5·2. Their twins (and the text, for 2285·89) have "+". Signs of
  M_E are printed inconsistently ("+1773·2", "+5303·1" but "12331·3", "10644·4"); kept.
- PDF 29, sideways table: the t⁵ and t⁶ entries of the M_N column have no leading sign (the
  other columns have one). The t⁶ M_N entry ends "(sin ϕ)⁴" (4, not 2), clear at zoom.
- PDF 33: ∇² is printed with "− 1/(cos ϕ)² ∂²/∂λ²". The usual Laplacian has "+"; the minus is
  clear at zoom. Kept.
- PDF 27, equation (8): the "Additional errata" slip (PDF 17) corrects this equation ("For cot
  read ..."). Transcribed as printed on p. 9, with a comment; the correction belongs to the
  errata entry.

## Marks not transcribed (meaning unaffected)

- PDF 23 ("ocean of uniform") and PDF 25 ("performed exactly"): stray strokes on the paper run
  through the words. Comments in the file.
- PDF 26: a stray vertical stroke before "M_N 800679·0" (−δλ, 6·0), and a dot in the empty
  −4δλ, 6·6 cell. Not transcribed.
- PDF 31: a raised point after "800000" in the note, read as a speck. Comment in the file.
- PDF 29: show-through from p. 12 and the signature mark "2—2" (left out).

## Conventions to add

- Raised decimal point: this entry follows the tentative rule (`{\cdot}` in mathematics, "·" in
  text), including every number in the tables. The convention is still unsettled; this entry
  has hundreds of instances, so they are not flagged one by one.
- Ditto marks ",," in tabulated arithmetic: `\text{,,}`.
- Baseline-dot product "a . b": `\,.\,`.
- Sideways tables: set upright as ordinary `table`s, with a supplied title where none is
  printed (comment in the source).
- Equation references in a book chapter: `xref text="global"` (prints "(2.1)").

## Renumbered divisions

None.

## Render risks for the worker

- `ch2-table-initial` has 14 columns and `ch2-table-expansions` has 4 columns of long formulas.
  Both were set sideways in print, and in the PDF build they will be wider than the text block.
  The worker should look at them on the page.
