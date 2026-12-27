# Notes: ch7, Chapter VII, The arrangement of points and instants (pp. 149-155, PDF 167-173)

## What was done
- Read PDF 167-173 (page images and OCR). Zoomed: conditions (i)-(iii) and 7/1(a) on PDF 167
  (subscripts at 600 dpi); the dynamical equations, the continuity equation, σ̄ and the
  step-over paragraph on PDF 168; times, the heat equation and eq. (1) on PDF 169; eq. (2),
  the θ series (θ₄'s fractions at 600 dpi) and the table on PDF 170; ∂/(cos ϕ ∂λ) and
  "transformation, from" on PDF 173.
- Wrote `source/entries/ch7.ptx`: 6 sections (7/0-7/5), 8 displays (2 numbered), 1 table,
  2 figures (cropped), 2 footnotes. Page comments for pp. 149-155.
- Display count per page, original against file: 167: 1/1; 168: 4/4; 169: 1/1; 170: 2/2
  (plus the table); 171: 0/0; 172: 2 figures; 173: 0/0.
- Figures cropped with `./scan crop`: `assets/ch7-figure-A` (PDF 172, box 36 60 454 270 pt;
  the first crop cut the "(" of "(P, M)" and was widened), `assets/ch7-figure-B` (PDF 172,
  box 44 385 444 266 pt). The "Fig. A." / "Fig. B." labels and captions are not in the crops.
- Table values checked by computation: the Exact column agrees with e^(−t) and the
  "advancing time-steps" column with 0·8ⁿ − e^(−t) to the last digit. θ₄'s coefficients sum
  to 1 (−5 + 20 + 12 = 27) and θ₅'s to 1 (−1823 + 1785 + 4950 + 2000 = 6912), supporting the
  readings.
- `./scan validate`: clean; every reference has its target.
- No macros added to `source/main.ptx`.

## OCR errors corrected from the image (not misprints)
"Ir" → "It" (small capitals), "u-seale" → "u-scale", "4" → A, "oa" → δA/δu (PDF 167);
"are" → "arc", "&" → σ̄, "22" → R, "a/et" → ∂/∂t, "éwo" → *two* (PDF 168); "assigu" → "assign",
"symbol]" → "symbol", "14"" → 1½ʰ, "06/at = 0°0/é2’" → ∂θ/∂t = ∂²θ/∂z² (PDF 169);
"mtroduced" → "introduced", "made.about" (speck) → "made about" (PDF 171); "whieh" →
"which", "suecessive" → "successive" (PDF 173). All formulas were read from the image.

## Judgments for the reviewer
- **Divisions** (PDF 167-173): Ch. 7/0 … 7/5 are `section`s titled in sentence case (the page
  has small capitals), following ch11's pattern (`ch7-sec-N`). See "Renumbered divisions".
- **h₆** (PDF 167, 7/1(a)): "bounded by h₈ and h₆". The second subscript is small and worn;
  at 600 dpi its shape differs from the 8 of the first and reads as 6, which is also what R₈₆
  requires. A reviewer may wish to confirm.
- **Inline fractions** δA/δu (PDF 167, conditions (i), (iii)), ∂p/∂h (PDF 167) and
  ∂/(cos ϕ ∂λ) (PDF 173) stand inside the text line (the lines are opened to fit them), so
  they are `<m>` with `\dfrac`, not displays.
- **Arrangement diagrams** (PDF 167, 7/1(b); PDF 168, 7/1(c)): the little typeset schemes of
  letters (M_E, R, M_N with "to ↑ north", "→ to east"; P around M_E and M_N) are written as
  displays with `array`, not cropped, since they are type, not drawings.
- **Eq. (1)** (PDF 169): one `md` of four rows: θ₁, θ₂, a row of dots, θₙ; only the last is
  numbered, as printed. The dotted row is `\ldots` repeated. **Eq. (2)** (PDF 170): one
  numbered row; "differentiating (1)" is an `xref` to eq. (1). Book numbering makes them
  7.1 and 7.2.
- **θ series** (PDF 170): one unnumbered `md` of five aligned rows; the words to the right of
  each formula ("an uncentered first step." etc.) are `\text{}` after `\qquad` (the page sets
  them in a loose column).
- **The "." multiplication point** (δt . ∂θ₀/∂t) is written `\,.\,`, as the conventions'
  example on PDF 242 does.
- **Hours** 0ʰ, 1½ʰ, 3ʰ, 6ʰ, 12ʰ (PDF 169) as `0^{\text{h}}`, `{1\tfrac{1}{2}}^{\text{h}}`
  (as ch11 writes 16ʰ).
- **Table** (PDF 170): unnumbered and uncaptioned, so a bare `tabular` (no `xml:id`
  possible). Its header has row-spanning cells ("t time", "Exact" over three header rows;
  "θ by advancing…", "θ by Maclaurin…" over two); PreTeXt has no row span, so these heads stand
  in the first header row and the cells beneath are empty. "θ by centered time-steps…"
  spans four columns and "Excess of approximate over exact" six, as printed. Negative entries
  use U+2212 (−·0187); decimals with the raised point (·0000) in text.
- **Paragraph labels**: conditions (i), (ii) of 7/0, (a), (b), (c) of 7/1 and (ii) of 7/2
  are paragraphs with `xml:id`s; "conditions (i) and (ii)", "condition (c) … (b) and (a)",
  "It satisfies (a), (b), (c)", "(ii) above" are `xref`s with the printed label.
- **Figures** (PDF 172): Fig. A, Fig. B become PreTeXt Figures 7.1, 7.2; every mention
  ("Fig. A", "The figures (A) and (B)", "Fig. A on p. 154") is an `xref` with the printed
  words. Footnote "* p. 154." points to Fig. A (both figures are on p. 154). Fig. B's caption
  "See p. 153." is an `xref` to the 7/4 paragraph that discusses the joints
  (`ch7-sec-4-joints`). Labels in the figures (Wilderness, Cultivated, Ocean, Land) are part
  of the crops.
- **References**: "frontispiece" → `xref` to `frontispiece`; "Ch. 2" → `ch2`; "Ch. 3/5",
  "Ch. 3/6" → `ch3-section-square-chequer`, `ch3-section-summary` (ch3's sections are not
  renumbered: 3/1-3/6 are 3.1-3.6); "Ch. 7/1", "Ch. 7/2" → own sections.
- **Footnote** (PDF 167): *Vide* is `em`, *Proc. Lond. Math. Soc.* is `pubtitle`.
- **Degrees** 63°, 70°, 90° (PDF 173) are `<degree/>` (validation asks for it).
- **"transformation, from"** (PDF 173): the comma sits a little low and apart from the word;
  read as a comma.
- **Hyphenation**: line-end breaks joined (distribution, observations, climatological,
  conventional, substitutions, tabulated, transformation). "time-steps" (PDF 171, broken at
  the line end) keeps its hyphen as in "time-steps of 0·4" and "time-step" printed mid-line;
  "co-ordinates" (PDF 173) is hyphenated mid-line and kept; "coordinate differences" (PDF 168)
  is printed solid and kept.
- **Raised decimal point**: 0·2, 0·4, 0·5 in text; `0{\cdot}2` in math (conventions, rule not
  yet settled).

## Looks wrong in the original (kept as printed, confirmed on a zoom)
- PDF 167, Ch. 7/1(a): "p₈ − p₆ = gR₈₈" (both subscript digits clearly 8 at 600 dpi), while
  the same sentence continues "where R₈₆ is the mass…" and PDF 168 prints "gR₈₆ = p₈ − p₆".
  A comment marks it in the source.

## Unreadable
None.

## Renumbered divisions
| printed | PreTeXt | xml:id |
|---|---|---|
| Ch. 7/0 | Section 7.1 | ch7-sec-0 |
| Ch. 7/1 | Section 7.2 | ch7-sec-1 |
| Ch. 7/2 | Section 7.3 | ch7-sec-2 |
| Ch. 7/3 | Section 7.4 | ch7-sec-3 |
| Ch. 7/4 | Section 7.5 | ch7-sec-4 |
| Ch. 7/5 | Section 7.6 | ch7-sec-5 |
| Fig. A | Figure 7.1 | ch7-fig-A |
| Fig. B | Figure 7.2 | ch7-fig-B |

References elsewhere in the book to "Ch. 7/n" should lead to `ch7-sec-n` (ch11 already has
XREF comments for Ch. 7/3, 7/4, 7/5). The frontispiece caption refers to "Chapters 3 and 7".

## Conventions to add
- Hours as `0^{\text{h}}`, fractional hours `{1\tfrac{1}{2}}^{\text{h}}`.
- Multiplication point printed as a period between factors: `\,.\,`.
- Negative numbers in table cells as text with U+2212 and the raised point (−·0187).
- Small typeset arrangement schemes of letters (no drawing) as `md` with `array`.
- Table header cells that span rows: put in the first row, empty cells beneath.
