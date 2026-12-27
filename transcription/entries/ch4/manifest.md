# Manifest: ch4, Chapter IV, The fundamental equations (pp. 21–114, PDF 39–132)

## 1. Front matter
Chapter heading "CHAPTER IV / THE FUNDAMENTAL EQUATIONS" at the top of PDF 39. No byline.
Ends at the foot of PDF 132 (Ch. 4/10/4); Ch. V begins on PDF 133.

## 2. Divisions
Printed "Ch. 4/n" → `section` (PreTeXt 4.1–4.11); printed "Ch. 4/n/k" → `subsection`
(unnumbered at `divisions level="2"`). Titles in sentence case (small capitals on the page).
Unnumbered centred bold subheads and bold/italic run-in heads → titled `paragraphs`.

| printed | element | xml:id | PDF |
|---|---|---|---|
| Ch. 4/0 General | section | ch4-sec-0 | 39 |
| Ch. 4/1 Characteristic equations of dry and moist air | section | ch4-sec-1 | 41 |
| Ch. 4/2 The indestructibility of mass | section | ch4-sec-2 | 41 |
| Ch. 4/3 The conveyance of water, … | section | ch4-sec-3 | 43 |
| Ch. 4/4 The dynamical equations, … | section | ch4-sec-4 | 48 |
| Ch. 4/5 Adiabatic transformation of energy | section | ch4-sec-5 | 53 |
| 4/5/0, 4/5/1, 4/5/2 | subsection | ch4-sec-5-0 … 5-2 | 53, 59, 61 |
| Ch. 4/6 Uniform clouds and precipitation | section | ch4-sec-6 | 61 |
| Ch. 4/7 Radiation | section | ch4-sec-7 | 64 |
| 4/7/0, 4/7/1, 4/7/2 | subsection | ch4-sec-7-0 … 7-2 | 64, 64, 75 |
| Ch. 4/8 The effects of eddy motion | section | ch4-sec-8 | 83 |
| 4/8/0 … 4/8/7 | subsection | ch4-sec-8-0 … 8-7 | 83–112 |
| Ch. 4/9 Heterogeneity | section | ch4-sec-9 | 112 |
| 4/9/0 … 4/9/8 | subsection | ch4-sec-9-0 … 9-8 | 112–121 |
| Ch. 4/10 Beneath the earth's surface | section | ch4-sec-10 | 122 |
| 4/10/0 … 4/10/4 | subsection | ch4-sec-10-0 … 10-4 | 122–132 |

## 3. Numbered items
- Equations: printed (1), (2), … restarting in each division (and 1a–1d in 4/4, 10a, 11a, 11b in
  4/8/0). Each displayed equation is a numbered `mrow`, id `ch4-eq-<division>-<label>`
  (`ch4-eq-3-25`, `ch4-eq-5-0-14`, `ch4-eq-4-1a`); `<!-- Original: (n) of Ch. 4/… -->` before it.
- Numbered statements in prose (label at the end of a paragraph after a leader): `p` with the
  same id pattern and the printed label kept in the text: 4/2 (4); 4/3 (9), (10), (11);
  4/7/1 (1), (2), (4), (11), (14); 4/7/2 (2); 4/8/0 (1), (2), (3), (4), (10), (10a), (11), (11a);
  4/8/2 (10); 4/8/3 (3); 4/9/1 (1); 4/9/4 (5). 4/5/0 (5) is an italic statement → `theorem`.
- Tables (no printed numbers): ids `ch4-table-*` where titled (`table`), bare `tabular` otherwise.
- Figures: two, unnumbered and uncaptioned in print (PDF 65, 96): `ch4-figure-radiation-absorption`
  (assets ch4-figure-1), `ch4-figure-eddy-diffusivity` (assets ch4-figure-2).
- Footnotes: `ch4-fn-*`, one per printed note (doubled marks recorded in comments).
- Bibliography of Ch. 4/8/7: 35 numbered items as `p` with ids `ch4-bib-eddy-1` … `-35`,
  cited in the text as (3), (8), … by `xref text="custom"`.

## 4. Numbering
Book numbering (porism.numbering="book"): sections 4.1–4.11, equations 4.n in one run for the
chapter; printed labels kept in comments.

## 5. Macros (added to main.ptx; forms provisional, see notes)
`\absorptivity` (small-capital Λ), `\stefan` (reversed C Ↄ), `\scatterivity` (struck f),
`\partitioncoef` (≋), `\copticmi` (ⲙ), `\copticshai` (ϣ), `\copticjanja` (ϫ),
`\vapourdensity` (hooked F → \mathcal{F}), `\leafevaporation` (leaf sign → ♡).

## 6. Bibliography
Inline lists only (4/7/1 "Some Papers on Long-Wave Radiation", 4/7/2 "Publications on Solar
Radiation", 4/8/7 list of 35). No `biblio` elements; no DOIs looked up (no network).

## 7. Figures and tables
Figures: PDF 65 (radiation curve and absorption bands, crop box 64,144,398,462 pt), PDF 96
(eddy-diffusivity diagram, crop box 72,244,377,415 pt). Sideways tables: PDF 80, PDF 102.
Large ruled tables: PDF 71, 90–93.

## 8. Render risks
Unicode in `\text{}`: Ↄ, ≋, ⲙ, ϣ, ϫ, ♡ (need a font with these glyphs in the PDF build).
`\not f` for the struck f. `\mathfrak{m}`, `\mathcal{V}`, `\mathcal{F}`, `\boldsymbol{\omega}`.

## 9–12. Unreadable, looks wrong, judgments, advice
See notes.md.
