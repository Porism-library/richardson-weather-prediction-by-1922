# Notes: ch11, Chapter XI, Some remaining problems (pp. 217-222, PDF 235-240)

## What was done
- Read PDF 235-240 (page images and OCR). Zoomed: the integrals and display on PDF 236; the
  quoted titles on PDF 236; log p / log θ / p, ρ and the footnotes on PDF 238; eq. (1), the
  numbers with units, eq. (2) (second line at 600 dpi) and the footnotes on PDF 239; the
  shear passage on PDF 240; two specks on PDF 235.
- Checked the errata (PDF 16) and the additional errata slip (PDF 17): none concern
  pp. 217-222.
- Wrote `source/entries/ch11.ptx`: 6 sections (11/0-11/5), 4 titled `paragraphs` in 11/1,
  4 displays (2 numbered), 14 footnotes, no figures, no tables. Page comments for pp. 217-222.
- Display count per page, original against file: 235: 0/0; 236: 1/1; 237: 0/0; 238: 0/0;
  239: 3/3; 240: 0/0.
- `./scan validate`: clean; every reference has its target.

## OCR errors corrected from the image (not misprints)
"it ts reasonable" → "it is reasonable", "all: these" → "all these" (PDF 235);
"ép¢/et" → ∂p_G/∂t, "{ vn,dh, | »ydh" → ∫v_E dh, ∫v_N dh (PDF 236); "JJ =0" → H = 0,
"log 0" → log θ, "p, p" → p, ρ, "Weare" → "We are", "hypothesist" → hypothesis†, "Soe." → "Soc.",
"xvi." → "XVII." (PDF 238); "diftusivity", "Jowrnal", "165 and 17" 20" → 16ʰ and 17ʰ 20,
"10°cm’sec™" → 2 × 10⁸ cm² sec⁻¹, "Uy" → v_H, "Cy" → C_X / C_Y / C_H as the image shows
(PDF 239); "229" running page number ignored (PDF 240).

## Judgments for the reviewer
- **Divisions** (PDF 235-240): Ch. 11/0 … 11/5 are `section`s titled in sentence case (the page
  has small capitals). See "Renumbered divisions".
- **Subheads in 11/1** (PDF 235, 236): "Pattern", "Wind", "Temperature", "Water in Clouds",
  centred bold, unnumbered: titled `paragraphs`, so that no number is added.
- **Duplicated footnote mark** (PDF 236): † is printed after both "…ratio of pressure to
  temperature" and "Cracker balloons for signalling temperature", with one note
  (*Professional Notes*, Nos. 18 and 19), which covers both. Attached to the second mark;
  the first recorded in a comment.
- **Footnote marks moved outside quoted titles** (PDF 236): the page sets †, †, ‡ inside the
  quotation marks; PreTeXt allows no `fn` inside `articletitle` (or `q`), so each `fn` follows
  the closing quotation mark. The closing comma / full stop stay inside the titles as printed.
- **Arc over stress pairs** (PDF 239, 240): yh, hx, xy under an arc, written
  `\overset{\frown}{yh}`.
- **Eq. (2)** (PDF 239): three lines with one number and a right brace: one numbered `mrow`
  holding `\left.\begin{aligned}…\end{aligned}\right\}.`
- **Eq. (1)** (PDF 239): words in a fraction, written with `\text{}`.
- **Equation numbers**: (1), (2) of Ch. 11/4 become 11.1, 11.2 (book numbering);
  "Equations (2)", "equations (2)" (PDF 240) are `xref`s to eq. (2).
- **Times** 16ʰ, 17ʰ 20, 7ʰ (PDF 239, 240): `16^{\text{h}}` etc.
- **Raised decimal point**: "0·1 metre/sec" (PDF 235) in text; `3{\cdot}6` in math
  (PDF 239 footnote ‡), as the conventions say (rule not yet settled).
- **Page references into ch4**: "p. 76" (PDF 238, footnote †) and "p. 73" (PDF 239) both fall
  in Ch. 4/8/1 (PDF 94 and PDF 91); written with XREF comments naming Ch. 4/8/1 and what
  is meant (the Taylor/Schmidt argument on p. 76; the table entry, Richardson (32), on p. 73).
- **"the map on p. 184"** (PDF 235): the map of points on PDF 202, in Ch. 9/1 (the survey's
  ch9 figure); XREF comment.
- **"frontispiece"** (PDF 235): `xref` to the entry `frontispiece`.
- **Small capitals**: "The" (chapter opening) in ordinary case; "XXI" (PDF 235 footnote) and
  "XVII." (PDF 238 footnote) as capitals.
- *Ibid.* (PDF 239) is `em`; *vice versa* (PDF 240) is `em`.
- **Specks**: a hairline stroke runs through "is" in "it is reasonable" (PDF 235); a speck
  before "continuous" (PDF 236) is not a quotation mark; dots in "reasons all these" (PDF
  235) are specks. All read at their sensible reading; comment kept for the first.
- **"co-ordinate"** (PDF 237) is hyphenated mid-line and kept; "coordinated", "coordinate"
  (PDF 237, 240) are printed solid and kept. "eddy-stresses" (PDF 240, broken at the line
  end) keeps its hyphen like "eddy-shearing", "eddy-viscosities" printed mid-line.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 239, eq. (2), second line: the bracketed term is ∂v_H/∂h; ∂v_H/∂x is what the
  shear hx requires.
- PDF 239, footnote ‡: "3·6 × 10⁸ cm sec⁻¹": the text gives diffusivity in cm² sec⁻¹.
- PDF 238: "those to log p, log θ, instead of p, ρ": θ against ρ.
- PDF 235: "£1000,000,000" (comma grouping as printed).

## Renumbered divisions
| printed | PreTeXt | xml:id |
|---|---|---|
| Ch. 11/0 | Section 11.1 | ch11-sec-0 |
| Ch. 11/1 | Section 11.2 | ch11-sec-1 |
| Ch. 11/2 | Section 11.3 | ch11-sec-2 |
| Ch. 11/3 | Section 11.4 | ch11-sec-3 |
| Ch. 11/4 | Section 11.5 | ch11-sec-4 |
| Ch. 11/5 | Section 11.6 | ch11-sec-5 |

References elsewhere in the book to "Ch. 11/n" should lead to `ch11-sec-n`.

## Conventions to add
- Section ids `chN-sec-M` for printed "Ch. N/M" (`ch11-sec-0` for Ch. 11/0).
- The arc over a pair of axis letters naming a stress (yh, hx, xy) is `\overset{\frown}{..}`.
- Hours as superscript h: `16^{\text{h}}`.
- Footnote marks printed inside quoted titles go just after the `articletitle`.
