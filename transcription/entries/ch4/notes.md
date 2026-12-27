# Notes: ch4, Chapter IV, The fundamental equations (pp. 21–114, PDF 39–132)

## What was done
- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), conventions.md, survey.yml,
  and the finished entries ch10, ch11 for the book's house style.
- Read every page PDF 39–132 from the page image with the OCR beside it; mathematics,
  tables and doubtful words from zooms (300–1200 dpi; zooms kept in `zoom/`).
- Wrote `source/entries/ch4.ptx`: 11 sections (4/0–4/10), 31 subsections, about 330
  displayed equations, 23 tables, 2 figures (cropped, not redrawn), about 95 footnotes, a
  35-item numbered bibliography (4/8/7). Page comments for pp. 21–114.
- Added nine macros to `source/main.ptx` (listed below). Nothing else in main.ptx changed.
- `./scan validate`: clean; every reference has its target.
- Display count: I transcribed each display page by page while reading the page image, and
  rechecked the dense pages (PDF 49, 52, 59–60, 70, 95, 98–99, 106, 109, 115–121) on zooms,
  but I did not keep a separate per-page tally. A reviewer comparing page by page should
  find one `md` per printed display. Exceptions, on purpose: equations printed in the run of
  a line with a dotted leader and number are displays (`md`); numbered *statements in words*
  (see below) are paragraphs.

## Renumbered divisions
| printed | PreTeXt | xml:id |
|---|---|---|
| Ch. 4/0 … Ch. 4/10 | Section 4.1 … 4.11 | ch4-sec-0 … ch4-sec-10 |
| Ch. 4/n/k | subsection, unnumbered (divisions level 2) | ch4-sec-n-k (e.g. ch4-sec-8-3) |

References elsewhere in the book to "Ch. 4/n" should lead to `ch4-sec-n`, to "Ch. 4/n/k" to
`ch4-sec-n-k`, and to "Ch. 4/n # m" (or "Ch. 4/n/k # m") to `ch4-eq-n-m` (`ch4-eq-n-k-m`),
e.g. Ch. 4/3 #25 → `ch4-eq-3-25`, Ch. 4/8/0 #17 → `ch4-eq-8-0-17`. Numbered statements in
words have the same id pattern (Ch. 4/8/0 #1 → `ch4-eq-8-0-1`). Bibliography item (n) of
4/8/7 → `ch4-bib-eddy-n`.

**For the reviewer:** with `divisions level="2"` the subsections print no number, so the
printed "4/8/3" is visible only in comments. If the book wants the printed numbers visible
(they are cited constantly), a book-wide decision is needed (e.g. a deeper division level,
or the printed number in each title); I did not put numbers into titles, following ch11.

## Equation numbering (judgment)
Book numbering is used: every printed display label becomes a `number="yes"` mrow, numbered
4.1, 4.2, … in one run for the chapter (the print restarts at (1) in each division). Printed
labels are in `<!-- Original: (n) of Ch. 4/… -->`. Numbered statements in words, which the
page sets as running text ending in a dotted leader and "(n)", are paragraphs with the printed
label kept in the text and an xml:id, cited by `xref text="custom"`: 4/2 (4); 4/3 (9)–(11);
4/7/1 (1), (2), (4), (11), (14); 4/7/2 (2); 4/8/0 (1)–(4), (10), (10a), (11), (11a); 4/8/2
(10); 4/8/3 (3); 4/9/1 (1); 4/9/4 (5). Consequence: PreTeXt's run skips them, so e.g. the
display printed (5) in 4/2 directly follows (3) in PreTeXt's count. 4/5/0 (5) (italic, called
"the above theorem" on the next page) is a `theorem` with "(5)" kept in its text.

## Uncertain readings (a reviewer should check on the scan)
- **Subscripts 6 and 8** are almost indistinguishable at this size in several places; read
  from the structure as much as from the glyph: Ch. 4/3 #13, #14 (PDF 45, read at
  600–1200 dpi), Ch. 4/7/1 #18 and the sentence before it (PDF 74), Ch. 4/8/2 #6, #7
  (PDF 98, at 900 dpi the page seems to show μ₈ on the left of (7) and "p₈ − p₈" in a
  denominator; I wrote μ₆, (μ₈−μ₆)/(p₈−p₆), (μ₆−μ₄)/(p₆−p₄), which the text "for the stratum
  h₈ to h₆" and "correctly centered at the boundary" require). These change the mathematics.
- Ch. 4/4 #3–5 (PDF 49): the orders of magnitude under the terms are set with `\underset`;
  where several stand under one fraction they are written in a row. The "?" marks are printed.
- Ch. 4/7/1 (PDF 69), first unnumbered display: the term reads E(1 + (Λ sec ζ/g) ζ . dp) with
  a ζ after the fraction, as printed.
- Ch. 4/6 (PDF 62–63): the velocity of fall is a script capital V → `\mathcal{V}`.
- PDF 113, table: a faint dash before the first "0·0" of the Farnborough rows (minus?), and
  "0 2" with no decimal point; kept as 0·0 and 0·2 with comments.
- Ch. 4/9/1 #6 (PDF 114) and Ch. 4/9/4 #6 last term (PDF 116): no bar is seen where the
  theory needs one; kept as printed with comments.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)
- PDF 53: "experimental versifications" (verifications).
- PDF 70, Ch. 4/7/1 #10: left side I₆ (the context wants I₈); confirmed at 1000 dpi.
- PDF 74: "Λ is calculated by putting ζ̄ in place of ζ in (13)" — (13) gives η, not Λ.
- PDF 79, Ch. 4/7/2 #6: "(Λ × f̸)" where (5) and the text have "Λ + f̸".
- PDF 95, Ch. 4/8/1 #22: no bar over v_Y in the second term (bar present in #23).
- PDF 99, Ch. 4/8/2 #12: exponent (p′)^0·280 against 0·289 elsewhere.
- PDF 109, Ch. 4/8/5 #7: left side χ − χ_G without the bar of (6), (8).
- PDF 46, Ch. 4/3 #18: second integral printed without dh.
- PDF 94: "asumes". PDF 102: "Latitnde". PDF 105: "J. Regers". PDF 128: "Radliffe
  Observations". PDF 130: "Helianthus annus". "Calendar" (for Callendar), "Rothamstead".
- PDF 76/78/82: Abbot's name is spelled "Abbot" throughout (kept).
- Additional errata slip (PDF 17) corrects p. 42 eq. 13 (PDF 60, Ch. 4/5/1 #13), p. 77 eq. 22
  and its footnote (PDF 95) and p. 89 (PDF 107). Not applied: transcribed as the page prints;
  comment at 4/5/1 #13.

## Judgments for the reviewer
- **Symbols of Ch. 12/2 not settled in conventions.md** — flagged here, every occurrence uses a
  macro so one change fixes all: `\absorptivity` small-capital Λ (absorptivity per density,
  4/7/1, 4/7/2, PDF 68–81) = `{\scriptstyle\Lambda}`; `\stefan` reversed C (PDF 68–74) =
  `\text{Ↄ}`; `\scatterivity` struck script f (PDF 79–81) = `{\not f}`; `\partitioncoef`
  three wavy lines (PDF 107, 110) = `\text{≋}`; `\copticmi` Coptic mi (PDF 107, 110) =
  `\text{ⲙ}`; `\copticshai` (PDF 126–129) = `\text{ϣ}`; `\copticjanja` (PDF 127–129) =
  `\text{ϫ}`; `\vapourdensity` hooked F (PDF 126–128) = `\mathcal{F}`; `\leafevaporation`
  leaf/heart sign (PDF 130–131) = `\text{♡}`. The text itself names shai and janja as Coptic
  letters (PDF 126, 127).
- **Ψ** (pressure in soil water, PDF 125–129) has curled arms; written `\Psi` as conventions.md
  provisionally says (not settled there). PDF 130–131: the saturated vapour density F(θ) is an
  ordinary italic F (a speck or broken prime follows it), not the hooked F.
- **Black-letter m** (mass of molecule, PDF 55) = `\mathfrak{m}`; ω as vector = `\boldsymbol{\omega}`.
- **Raised decimal point** kept (8·41 in text, `8{\cdot}41` in math) as conventions.md says.
- **Per cent sign** printed °/₀ written "%". **Ditto marks** written as `rq` elements.
- **Doubled footnote marks** (one note): PDF 59 (†, von Bezold/Neuhoff), 67 (*, Ångström/fig. 5),
  92 (* after 0·15 in two tables), 103 (* very small / unmeasured), 124 (‡,
  Scotia/Sverdrup), 125 (*, drain gauges/Greaves), 127 (*, charcoal/glass), 128 (*,
  researches/Calendar), 130 (*, Escombe/Wilson). Note attached to the first mark, the
  other recorded in a comment.
- **Footnotes inside tables** (PDF 92, 102) are `tn` table notes, as PreTeXt requires.
- **Ch. 4/4 #11–13** (PDF 52): the footnote mark * printed after [m v_H]₈ in each equation is
  kept as `{}^{*}` in the mathematics; the note is attached to the sentence before the display.
- **Ch. 4/9 heading footnote** (*, "diverse" for "heterogeneous", PDF 112) hung on the first
  words of 4/9/0.
- **Tables with braces**: an entry joined by a brace to several rows is written once in the
  first row, with a comment (PDF 73, 90–93, 102). The two-column scheme on PDF 54 and the
  stratum table on PDF 61 are approximations of a braced layout (comments say so).
- **Sideways tables** PDF 80 and 102 transcribed as upright tables.
- **Figures** PDF 65 and 96 have no number or caption in print; the figure on PDF 96 takes its
  two printed lines under the notation key ("The numbers are log₁₀ of 10⁴c. See description on
  p. 79.") as caption; the axis label and key are in the crop. Crops include a reader's pencil
  mark (PDF 65).
- **Bibliography lists** (PDF 75, 82, 110–112) are plain paragraphs, authors' small capitals
  in ordinary case; 4/8/7 items keep their printed numbers.
- **Page references in the entry** are `xref text="custom"` with the printed words: p. 53 (table
  on PDF 71), p. 62 (table PDF 80), p. 72/73/75 (tables PDF 90–93), p. 76 (paragraph on PDF
  94), p. 79 (paragraph on PDF 97), p. 84 (table PDF 102), p. 92 (4/8/7), pp. 70, 71 (heat-flux
  paragraph PDF 88).
- **References to other entries**: Ch. 5, 6, 7, 8, 9 → `xref` to the entry. "Ch. 8/2/15"
  (PDF 107) → text plus `<!-- XREF: ch8, Ch. 8/2/15 -->`.
- **Small run-in heads** in bold or italic → titled `paragraphs`; bold words inside a sentence
  ("The Potential Temperature", "partition coefficient", …) → `term`.
- "co-ordinate" is printed hyphenated mid-line in 4/9 and kept; "coordinate" elsewhere as printed.

## Conventions to add
- Subsection ids `chN-sec-M-K` for printed "Ch. N/M/K"; equation ids `chN-eq-M-K-n`.
- Numbered statements in words: a paragraph with the printed label in the text and an xml:id.
- The Ch. 12/2 symbol macros above (names and provisional forms), for reuse in ch5, ch6, ch8,
  ch9, ch12.
- Fall velocity script V → `\mathcal{V}`; vector ω → `\boldsymbol{\omega}`; vector product
  brackets `[\boldsymbol{\omega}\,.\,\mathbf{v}]` as printed with the dot.
- Hours/days as superscripts `5^{\text{h}}`, `2^{\text{d}}` (as ch11).
