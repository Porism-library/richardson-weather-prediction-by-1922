# Notes: Ch. XII, Units and notation (printed pp. 223-229, PDF 241-247)

## What was done

- Pass 1: read PDF 241-247 (page images plus OCR text); manifest in `manifest.md`. Found
  the Ch. 4 sections holding the page references (pp. 27, 37, 50-51, 77, 89) from the
  running heads of PDF 45, 55, 68-69, 95, 107; p. 15 is in Ch. 2 (PDF 33).
- Pass 2: wrote `source/entries/ch12.ptx`: five sections (Ch. 12/1-12/5, PreTeXt 12.1-12.5,
  so no renumbering). The list of symbols is four bare `tabular`s, one per printed page
  (each page repeats its column heads). Every symbol, Ido word and reference was read at
  300 dpi; the special signs of PDF 245 at 600 dpi. Twelve macros were added to
  `source/main.ptx` (listed below).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count: PDF 246: 1 (integral abbreviation); PDF 247: 4 (W_{G8}; Laplacian;
  div_EN; the gradient definitions, 3 `mrow`s). Other pages have none. The file has the same.

## Renumbered divisions

None.

## Not settled: for a reviewer (each flagged in the source with a `FLAG` comment)

All on PDF 245, all from conventions.md entries marked "not settled". Each sign is a macro
in `source/main.ptx`, so one line changes it everywhere:

| sign | macro | provisional body | source |
|---|---|---|---|
| dalda | `\copticdalda` | `\text{ⲇ}` | conventions |
| mi | `\copticmi` | `\text{ⲙ}` | conventions |
| he (bold horned sign) | `\coptiche` | `\text{ϩ}` | conventions' guess (hori); conventions write `?` |
| shai | `\copticshai` | `\text{ϣ}` | conventions |
| janja | `\copticjanja` | `\text{ϫ}` | conventions |
| hooked italic F (vapour density in soil) | `\soilvapourdensity` | `\mathcal{F}` | my choice |
| leaf sign (heart outline, point down, stalk at top right) | `\leafevaporation` | `\heartsuit` | my choice |
| three stacked wavy lines (Schmidt's partition coefficient) | `\schmidtpartition` | `\text{≋}` | my choice |
| reversed C (Stefan's constant) | `\stefanconstant` | `\text{Ↄ}` | my choice. Ch. 4/7/1 (PDF 68) says the sign was chosen for its likeness to an enclosure with a small aperture |
| small-capital Λ (absorptivity per density) | `\absorptivity` | `\text{ᴧ}` | my choice |
| struck script f (scatterivity per density) | `\scatterivity` | `\text{ꞙ}` | my choice |
| ȣ-like loop (emissivity of interface) | `\interfaceemissivity` | `\text{ȣ}` | my choice |

- Ψ (pressure in water in soil) and Υ (with Φ, vertical velocity in the stratosphere):
  both printed with curled arms. At zoom the Ψ sign has a stem rising between the arms
  and the Υ sign does not, which agrees with the conventions' assignment. Written `\Psi`,
  `\Upsilon` and flagged, as the conventions ask.
- **Render risk:** the Unicode signs in `\text{}` (Coptic, ≋, Ↄ, ᴧ, ꞙ, ȣ) need a font that
  has them in the PDF build. Check the glyph report of the build.
- Raised decimal point (conventions: not settled): kept as `·` in text cells (2·71828,
  3·14159…, 2·0 km, 4·2, 7·2, 11·8) and `{\cdot}` in math (`-273^\circ{\cdot}1`,
  `0{\cdot}729211\times10^{-4}`), PDF 242, 244, 246.

## Judgments to check

- PDF 244: the first sign of the α/β pair is small and close to Latin a. It is read as α by
  its meaning (conventions, a / α).
- PDF 243: the symbol for "Velocity of cloud particles relative to air" is a script capital V,
  different from the italic V of the next (empty) row: `\mathcal{V}`.
- PDF 247: the nabla in v(∇v), (v∇)v and ∇² is heavy, like the Clarendon vectors. Written
  `\nabla` (plain, standard form); the vectors are `\mathbf{v}`.
- PDF 247: `div` is italic in the print: `\mathit{div}_{EN}`. The suffixes E, N, H (and the
  height subscripts G, C, L, A on PDF 246) are small italic capitals in the print, written
  as ordinary math capitals.
- Footnotes inside the tables of PDF 242 and 245 are `tn` table notes. PreTeXt allows no
  `fn` in a `tabular`, and the page prints them below the table anyway. They will be
  lettered, not marked †.
- PDF 242, † printed twice in each column (∂e and ∂n rows): the English note is attached
  at "distance eastwards" and the Ido note at "Disto vers esto". The second marks (∂n,
  "Disto vers nordo") are recorded in comments.
- PDF 245, "(dalda)†": the table note is set on the same line as the sign, since `tn` is not
  allowed inside `line`. The other Coptic signs keep the page's two lines (sign above its
  name).
- PDF 241, footnote ||: printed after "Couturat" inside the full stop and the closing
  quotation mark. PreTeXt allows no `fn` inside `q`, so it follows the closing quotation.
- Braces joining rows (x/y, A/B/C, E's two meanings, α/β, X/Y, Φ/Υ, the paired references)
  are rendered as stacked `line`s in one row. The braces themselves are typography.
- Dot leaders in the tables of PDF 246 are left out. The column heads, printed in small
  capitals ("ENGLISH", "IDO", "FURTHER DEFINITION OR REFERENCE"), and "M.S.L." are written
  in ordinary case and capitals.
- The page references are as printed with XREF comments: p. 37 → Ch. 4/5/0; pp. 50, 51 →
  Ch. 4/7/1; p. 27 → Ch. 4/3; p. 77 → Ch. 4/8/1; p. 89 → Ch. 4/8/4; p. 15 → Ch. 2.
- The running head of PDF 247, "Proposed general terminology for gradients", has no
  printed heading in the text. The gradient paragraphs stay in Ch. 12/5.

## OCR errors corrected from the image (not misprints)

"lemperatures"→Temperatures, "invelved", "beg made"→being made, "Dictionnatre",
"Absorptanee", "Moleeular", "reekoned", "Speeala … vortieado"→Specala … vorticado,
"direeiono"→direciono, "kapaeesi"→kapacesi (worn c's in the print, PDF 244).
Hyphenations joined: multiplica-tion, Inter-national, vege-tation, inter-face, atmo-sphere,
kompo-zanti, pro-ducts. Hyphens kept where they are part of the word (Eddy-viscosity,
sea-level, segun-vola, Denses-opla, mi-sfero, ad-supre, mezur-unajo, lapse-rate).

## Faint marks (sensible reading kept)

- PDF 245, Γ row, Ido: "po areo c po tempo". The bar of the e is worn; read "e" (Ido "and",
  as in the Ξ row), with a comment.
- PDF 243 (under "direktata vers esto") and PDF 245 (Ido column between the Θ and Ξ rows):
  curved hairline scratches, not the book's. Ignored.
- PDF 241 "guïded" and PDF 247 "remainéd", "same˙": specks over letters. Ignored.

## What looks wrong in the original (kept as printed)

- PDF 245: the reference for Stefan's radiation constant is "Ch. 4/7/1 #" with no equation
  number.
- PDF 243: the capitals skip O (N is followed by P). Probably intended, since O is not
  used as a symbol.
- PDF 244/245: "Turbulivity *" and "Scatterivity *" put the "not in the dictionary"
  asterisk on English words.

## Conventions to add

- Table footnotes (in a list of symbols or any `tabular`) are `tn`.
- Brace-grouped rows of a table: stacked `line`s in one cell, no brace.
- Script capital V (velocity of cloud particles relative to air): `\mathcal{V}`.
- Heavy nabla: `\nabla`.
- Italic operator name div: `\mathit{div}`.
- Small italic capitals used as subscripts/suffixes (G, C, L, A, E, N, H): ordinary math
  capitals.
- Dot leaders in tables: left out.
