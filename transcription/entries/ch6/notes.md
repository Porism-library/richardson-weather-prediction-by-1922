# Notes: Ch. VI, Special treatment for the stratosphere (ch6)

Printed pp. 125–148, PDF 143–166. Written to `source/entries/ch6.ptx`; `./scan validate`
is clean ("validation: clean; references: every one has its target").

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md), the conventions file,
  the survey, and the finished entries ch3, ch11, ch12 and their reviews, and followed
  their choices: `ch6-sec-N` ids, renumbered divisions listed, sentence-case titles,
  plain `xref` for a local equation, `xref text="custom"` for "Ch. 6/3 # 14" and the like,
  FLAG comments for unsettled conventions.
- Prose from `./scan pagetext`, checked against the page images; every display read from
  zooms (300 dpi, 600 dpi where a sign or exponent was in doubt).
- Two figures cropped (`assets/ch6-figure-1`, `-2`); no redrawing.
- Display count checked page by page against the scan (PDF 144: 8; 145: 9; 146: 4; 149: 3;
  150: 2; 151: 6; 152: 3; 153: 1; 154: 8; 155: 5; 156: 10; 157: 7; 158: 5; 159: 2;
  160: 9; 161: 7; 162: 5; 164: 2; 165: 7). They match.
- No macro added to main.ptx.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Ch. 6/0 | Section 6.1 | ch6-sec-0 |
| Ch. 6/1 | Section 6.2 | ch6-sec-1 |
| Ch. 6/2 | Section 6.3 | ch6-sec-2 |
| Ch. 6/3 | Section 6.4 | ch6-sec-3 |
| Ch. 6/4 | Section 6.5 | ch6-sec-4 |
| Ch. 6/5 | Section 6.6 | ch6-sec-5 |
| Ch. 6/5/1 | Subsection 6.6.1 | ch6-sec-5-1 |
| Ch. 6/5/2 | Subsection 6.6.2 | ch6-sec-5-2 |
| Ch. 6/6 | Section 6.7 | ch6-sec-6 |
| Ch. 6/7 | Section 6.8 | ch6-sec-7 |
| Ch. 6/7/1 | Subsection 6.8.1 | ch6-sec-7-1 |
| Ch. 6/7/2 | Subsection 6.8.2 | ch6-sec-7-2 |
| Ch. 6/7/3 | Subsection 6.8.3 | ch6-sec-7-3 |
| Ch. 6/8 | Section 6.9 | ch6-sec-8 |

Targets that other entries may cite (e.g. ch12 cites "Ch. 6/6 # 22, 23"): equation
`ch6-eq-<division>-<printed number>`, e.g. `ch6-eq-6-22`, `ch6-eq-6-23`,
`ch6-eq-7-2-15a`; statements `ch6-statement-3-13`, `ch6-statement-3-14` ("Ch. 6/3 # 14",
cited often, also from Ch. 8 probably), `ch6-statement-5-2-1`.

## What looks wrong in the original (kept as printed)

The book's own "Additional errata" slip (PDF 17) corrects several of these; nothing from it
was applied.

- PDF 154, Ch. 6/6 (9): the bracket opened before 1/sin φ in the middle member closes after
  "= −1/a": `∂/(a∂φ)(1/sin φ = −1/a) cot φ/sin φ`. The errata slip gives a corrected last
  form.
- PDF 154–156, Ch. 6/6 (8), (10), (22): the errata slip adds a term to (8), changes the sign
  of the last form of (10) and the sign before the second product in (22), and says the
  change carries into #11, 17, 18, 22, 23 and Ch. 6/7/2 #15 A, 18. All kept as printed.
- PDF 162, Ch. 6/7/2: "−1·4 × 10⁻² cm⁻¹ sec⁻¹", twice (display and the next paragraph).
  Zoomed at 600 dpi: the exponent is −2. The arithmetic (0·288 × 1·5 × 10⁻³ ×
  3·15 × 10⁻⁹) gives about 1·4 × 10⁻¹², which the −2·7° C per km per day also requires.
  Probably a misprint; kept, with a comment.
- PDF 165, Ch. 6/7/3 (6): the middle member has "− θ′/θ² ∂θ/∂e" where (5) has "+", and the
  last member has "+". Zoomed at 600 dpi: the minus is printed. Kept, with a comment.
- PDF 160–161, Ch. 6/7/2 (10), (12): numerators "b . d log p" with an italic d (600-dpi
  zoom) over a round ∂e, ∂n. Kept.

## Judgments for the reviewer

- **Equation numbers.** Following the standing rule for books (and ch11), every printed
  equation is `number="yes"` and PreTeXt numbers them 6.1 … through the chapter, though
  the page restarts at (1) in each division. In-chapter references written "(1)",
  "equation (18)" are plain `xref`s (they show PreTeXt's number); references written
  "Ch. 6/3 # 7" keep those words as custom link text. (15 A) (PDF 161) is numbered by
  PreTeXt like the others.
- **Labelled sentences.** Ch. 6/3 (13), (14) (PDF 150) and Ch. 6/5/2 (1) (PDF 153) are
  sentences of the text, not formulas, each with a label after a dotted leader. They are
  `p`s with ids, and the printed label "(13)", "(14)", "(1)" is kept as text at the end.
  These are the only places where a printed equation label shows in the output.
- **Multi-line displays with one number** (6/4 (3), (7), (8); 6/6 (8), (10), (11), (12),
  (14), (17), (22), (31); 6/7/2 (10), (12)): `md` with one numbered last `mrow`. Line
  breaks in 6/4 (7) and (8) are mine (the page sets each first line across the full
  measure, in small type).
- **(34), (35)** (PDF 158), printed on one line with both labels at the end: set as two
  numbered rows.
- **6/6 (17), (18)** (PDF 156) are in one `md` so that their equal signs align, as printed.
- **Bold type** (PDF 157): "the total upward momentum of the air above the level" and "the
  terms … which are required for the dynamical equations." are set bold in the middle of
  the paragraphs; marked `alert`. The bold run-in heading on PDF 149 ("Height-integral of
  density times a linear function of height.") is a titled `paragraphs` running to the
  end of Ch. 6/3.
- **Small type**: the equations 6/4 (7), (8) are in small print (the footnote says why);
  not marked.
- **Figures** (PDF 147, 148): each is a full page of two sideways graphs with one caption
  and no number; one `figure` per page. The crops are not rotated. The text's "p. 129",
  "p. 130" link to them.
- **Tables** (PDF 162, 163): bare `tabular`s with no title, since the page gives none. In
  the comparison table (PDF 163) the page's braces (Zürich/Strassburg joined to "10 to
  20 k"; "May" before a brace over 19ᵈ 8ʰ and 20ᵈ 8ʰ; place names standing between two
  lines and braced to both) are rendered as lines and rows, with comments. The dot leaders
  of the up-grades list (PDF 162) are left out; its ditto marks are typed ",, ,,".
- **Script M** (PDF 143): `\mathcal{M}_E`, the nearest standard form.
- **"Specialarb. II. 1"** and **"XIII Bd."**, **"Manual of Meteorology, IV"**: small-capital
  roman numerals written as capitals.
- **"See p. 10."** (footnote †, PDF 164): written with `<!-- XREF: ch2, page 10 (PDF 28),
  probably ... -->`; ch2 is not yet transcribed, and I did not check what p. 10 holds.

## Faint or broken marks (kept at the sensible reading, with comments)

- PDF 144, 6/1 (3): a speck before the first fraction.
- PDF 151, 6/4 (3): a speck over the v of the first ∂v_E.
- PDF 152, 6/5/1: the A of "197° A" is crossed by a speck.
- PDF 155, 6/6 (10), second line: a small raised dot after ∂λ, read as a centred dot.
- PDF 156, 6/6 (17): a speck after θ in the last ∂ log θ of the first line; (22): the
  subscript 2 of the second p₂ is faint and broken; (23): a colon-like mark read as a
  centred dot.
- PDF 165, 6/7/3 (6): the e of a denominator is worn and looks like c.

## Conventions followed, and flagged

- Raised decimal point (not settled): `8·41` in text, `8{\cdot}41` in math; a FLAG comment
  at each paragraph, display or table holding one.
- Υ with curled arms (Ch. 6/6 #21, 22, 23, 26, 27, 28, PDF 156–157): `\Upsilon`, FLAG at each
  occurrence. At zoom the sign is an upright capital with curled arms; Ch. 12/2 names it
  Υ (with Φ) for this very section, so the reading is the conventions' own.
- Stefan's constant, reversed C (PDF 152): the existing `\stefanconstant` macro, flagged.
- Latin v in γ_v, as the conventions say.

## Conventions to add

- Text degree signs are written `<degree/>` (validation-plus warns about U+00B0 in text);
  in mathematics `^\circ`.
- Superscript day and hour marks: `<m>19^{\text{d}}\,8^{\text{h}}</m>` (as ch11).
- A labelled sentence of the text (an "equation" that is a sentence) is a `p` with an id and
  its label typed at the end.

## Not done

HTML/PDF builds (left to the worker and reviewer, as instructed).
