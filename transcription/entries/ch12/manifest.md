# Manifest: Ch. XII, Units and notation (printed pp. 223-229, PDF 241-247)

## 1. Front matter

Chapter heading "CHAPTER XII / UNITS AND NOTATION" at the top of PDF 241. No byline (a
chapter of a single-author book). The entry ends at the foot of PDF 247 ("... perhaps a
mistake."); the Index of persons begins on PDF 248.

## 2. Divisions

| printed | title | PDF | xml:id |
|---|---|---|---|
| Ch. 12/1 | Units | 241 | `ch12-section-units` |
| Ch. 12/2 | List of symbols | 241-245 | `ch12-section-list-of-symbols` |
| Ch. 12/3 | Relationships between certain symbols | 246 | `ch12-section-relationships` |
| Ch. 12/4 | Subscripts for height | 246-247 | `ch12-section-subscripts-height` |
| Ch. 12/5 | Vector notation | 247 | `ch12-section-vector-notation` |

The running head of PDF 247 reads "Proposed general terminology for gradients", but no
heading is printed: the gradient paragraphs stay in Ch. 12/5.

PreTeXt numbers the sections 12.1-12.5, matching the printed Ch. 12/1-12/5.

## 3. Numbered items

No numbered displays, theorems or figures. Unnumbered items:

- PDF 241: six footnotes (*, †, ‡, §, ||, ¶).
- PDF 242-245: the list of symbols, one `tabular` per printed page (each page repeats the
  column heads), four columns: symbol, English, Ido, further definition or reference.
- PDF 242: footnote † (English and Ido versions, each marked twice).
- PDF 245: footnote † on "(dalda)".
- PDF 246: table of Ch. 12/3 (`tabular`); small table of heights (`tabular`); list of
  height subscripts (`dl`); one display.
- PDF 247: displays: W_{G8} (1), Laplacian (1), div_EN (1), gradients (1 display of 3 rows).

Display count: PDF 246: 1; PDF 247: 4. Other pages: 0.

## 4. Numbering

Book numbering (chapter-prefixed); nothing to add.

## 5. Macros and notation

Signs with no settled form (conventions.md: not settled), each made a macro in
`source/main.ptx` so a reviewer changes one line:

| macro | sign | provisional body |
|---|---|---|
| `\copticdalda` | dalda | `\text{ⲇ}` (convention) |
| `\copticmi` | mi | `\text{ⲙ}` (convention) |
| `\coptiche` | he | `\text{ϩ}` (convention suggests hori, form undecided) |
| `\copticshai` | shai | `\text{ϣ}` (convention) |
| `\copticjanja` | janja | `\text{ϫ}` (convention) |
| `\soilvapourdensity` | hooked script F | `\mathcal{F}` |
| `\leafevaporation` | leaf sign | `\heartsuit` |
| `\schmidtpartition` | three wavy lines | `\text{≋}` |
| `\stefanconstant` | reversed C | `\text{Ↄ}` |
| `\absorptivity` | small-capital Λ | `\text{ᴧ}` |
| `\scatterivity` | struck script f | `\text{ꞙ}` |
| `\interfaceemissivity` | ȣ-like loop | `\text{ȣ}` |

Other: script V (velocity of cloud particles, PDF 243) `\mathcal{V}`; Fraktur m
`\mathfrak{m}`; bold vectors `\mathbf{v}`; italic `div` `\mathit{div}`.

## 6. Bibliography

None (the footnotes of PDF 241 name addresses and one dictionary, `pubtitle`).

## 7. Figures and tables

No figures. Tables as listed in 3, all as bare `tabular`.

## 8. Render risks

The Unicode signs in `\text{}` above (Coptic, ≋, Ↄ, ᴧ, ꞙ, ȣ) need a font that has them in
the PDF build; footnotes inside `tabular` cells.

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original

- PDF 245: "Ch. 4/7/1 #" (Stefan's constant) has no equation number after #. Kept.
- PDF 243: no row for O (N is followed by P). Kept, as printed.

## 11. Judgments

See notes.md.
