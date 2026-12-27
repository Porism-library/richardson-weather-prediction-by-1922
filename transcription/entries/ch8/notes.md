# Notes: Chapter VIII, Review of operations in sequence (ch8)

Printed pages 156-180, PDF 174-198, from the chapter heading to the foot of PDF 198 (Chapter IX
begins on PDF 199). Prose from the OCR, checked against the page images. All mathematics read from
the images, with 216-300 dpi zooms of every display, and 600 dpi where the reading was in doubt
(ξ subscript on PDF 194, the denominator on PDF 195, "viâ" on PDF 180). `./scan validate`: clean,
and every reference has its target.

Counts: 5 sections, 30 subsections, 5 titled `paragraphs`, 16 footnotes (as many as the pages
print), 78 `md` displays (57 numbered rows).
Displays per page, checked against the scan: 175: 3, 176: 1, 177: 5, 178: 2, 179: 3, 180: 3,
181: 1, 182: 2, 183: 5, 184: 2, 185: 1, 186: 6, 187: 10, 188: 2, 189: 2 (+2, see below),
191: 7, 192: 5 (+5, see below), 193: 3, 194: 3, 195: 1, 196: 3, 198: 1.

## Structure
- Ch. 8/0-8/4 are `section`s; 8/2/1-8/2/27 and 8/3/1-8/3/3 are `subsection`s.
- The bold sans-serif heads in 8/2/6 are titled `paragraphs` (as in ch5). On PDF 182 the bold
  part is only "Increases of entropy by irreversible internal processes", and the sentence runs
  on ("such as the smoothing out of eddies or of patchiness by molecular diffusion."). The whole
  sentence is the title, so that no words are cut off. A comment marks this.
- The inline bold phrases are markup: "lattice-reproducing process" (PDF 174) is `term`; "first of
  these conditions", "second condition", "third condition" (PDF 180-181) and "saturated" (PDF 188)
  are `alert`.
- The small-type paragraph in 8/2/8 (PDF 184, "An alternative plan ...") is a plain `p` with a
  comment.
- The footnote on the heading of Ch. 8/3 (PDF 197, "See the Frontispiece") is hung on the first
  words of 8/3/1. PreTeXt allows no footnote in a title.
- The (i), (ii) of PDF 190 are an `ol` with marker "(i)". The (i), (ii) on PDF 188 run on inside a
  sentence and stay as text.

## Equation numbers
I used book numbering (`number="yes"`, PreTeXt numbers 8.1, 8.2, ...), as ch5 does. Each display
has an `Original` comment giving its printed number and subsection, because the printed numbering
restarts in 8/2/6, 8/2/11, 8/2/12, 8/2/14, 8/2/15 and 8/2/23. References "(n)" are default
`xref`s. "Ch. 8/2/11 # 5" (PDF 194) is an `xref` to ch8-eq-2-11-5, with the printed words as
custom text. Points to check:
- PDF 182 and 183: two displays are printed "(12)" in 8/2/6. Both are numbered; the second has
  the id ch8-eq-2-6-12b. Nothing in the chapter refers to (12).
- PDF 179: the table of α_μ values, closed by a brace and labelled (6), is a numbered `md`
  holding an `array`, so that its number stays in the run.
- PDF 180, (9)†, and PDF 184, (16*): the † and * are footnote marks printed by the equation
  numbers. The footnote follows the display, in the same paragraph.
- PDF 189 and 192 (8/2/15): the page gives numbers to sentences of prose: (1) "temperature
  changes continuously.", (2) "the flux of sensible heat ... evaporation.", (10) "Let Γ be ...
  absorbed by the soil.", (13) "ȣ is the emissivity ...", (14) "The rate of evaporation has
  been denoted by Ξ ... surface." (11) and (12) are clauses holding a formula. As in ch5, I set
  each as a numbered display, using `\text` split over several `mrow`s, with the number on the
  last line. For (1) and (10), the words that come before the numbered clause ("In other words,
  on crossing the interface,", "Next let us ... or not.") stay in the paragraph.
- PDF 191: "Flux of (potential temperature × mass) = ξ/g ∂τ/∂p ......Ch. 4/8/0 # 17." The page
  prints the reference where an equation number would go. I set it as text right after the
  display.
- PDF 191: the height-scale scheme (h_7 θ_7 ... z_13 θ_13) is an unnumbered `array` display,
  with its dot leaders written as `\cdots`.

## Renumbered divisions
| printed | PreTeXt | xml:id |
|---|---|---|
| Ch. 8/0 | Section 8.1 | ch8-sec-0 |
| Ch. 8/1 | Section 8.2 | ch8-sec-1 |
| Ch. 8/2 | Section 8.3 | ch8-sec-2 |
| Ch. 8/2/n (n = 1 ... 27) | Subsection 8.3.n | ch8-sec-2-n |
| Ch. 8/3 | Section 8.4 | ch8-sec-3 |
| Ch. 8/3/n (n = 1, 2, 3) | Subsection 8.4.n | ch8-sec-3-n |
| Ch. 8/4 | Section 8.5 | ch8-sec-4 |

Ids for this chapter's printed equations, for references from other chapters such as
"Ch. 8/2/11 # 5": ch8-eq-2-6-n (and ch8-eq-2-6-12b), ch8-eq-2-11-n, ch8-eq-2-12-n,
ch8-eq-2-14-n, ch8-eq-2-15-n, ch8-eq-2-23-n.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 181: "if the diffusion equation (1) is to hold". The diffusion equation of 8/2/6 is (8),
  and (1) is Hertz's formula. I kept the "(1)" as plain text, with no link, and added a comment.
- PDF 188 (8/2/13): "= 3182 − 2·51 θ × 10⁷ ergs grm⁻¹" is printed without brackets. The same
  formula is (3182 − 2·51 θ) × 10⁷ in (15) of 8/2/15 (PDF 192).
- PDF 194 (8/2/17): in "ξ_6/g · ... = ξ_0/g · (μ_7 − μ_5)/(p_7 − p_5)", the second ξ has
  subscript 0 at 600 dpi, where ξ_6 is meant. Kept as ξ_0.
- PDF 186: the last display of 8/2/11 ends "= μ_LG", but the text uses μ_GL for the air
  surrounding the leaves. Its numerator has μ_{G8} without a bar, where (5) has μ̄_{G8}. Both
  kept as printed.
- PDF 183: the first display reads dσ = α_ρ.dρ + α_p.dp + α_μ.dμ, with the terms in a different
  order from (2) on PDF 177 and the display on PDF 182. As printed.
- PDF 197: "Ch. 4/3/# 8" has a slash before #. I kept it in the text; the XREF comment names
  Ch. 4/3 # 8.
- PDF 186: the text says "lattice-producing" system, where PDF 174 and 198 have
  "lattice-reproducing" / "lattice reproducing". As printed.

## Unreadable / supplied
- PDF 189, eq. (1) of 8/2/14: the denominator prints "p" and then an empty space where the
  subscript belongs. I supplied p_8, from (2) and from the text ("(p_G − p_8) does not vary
  much"), and kept an `UNREADABLE` comment.

## Judgments for the reviewer
- **Coptic and invented signs** (conventions: not settled). I used the existing macros, with a
  FLAG comment at the first use in each paragraph or subsection:
  - latent heat ϒ-like sign: `\coptiche` (PDF 177, 178, 181, 192, 193). Footnote PDF 192 names
    it "he".
  - the two-looped sign for the turbulence coefficient for heat, "introduced in Ch. 4/8/4":
    `\copticmi` (PDF 184, 185, 189, 191, 193). conventions.md describes mi as "flux of heat at
    the interface, Ch. 4/8/4". Here the sign is a coefficient of turbulence that goes into that
    flux. Please check that it is the same sign.
  - dalda: `\copticdalda` (PDF 193; footnote names it).
  - shai, janja, hooked F, curled Ψ in 8/2/12: `\copticshai`, `\copticjanja`,
    `\soilvapourdensity`, `\Psi` (PDF 187-188). In (1) and (2) of 8/2/12, the flux F is a plain
    italic F, and only the F under d is the hooked sign.
  - Stefan's reversed C and the emissivity sign: `\stefanconstant`, `\interfaceemissivity`
    (PDF 192-193).
- **Raised decimal point** (conventions: not settled): written · in text and {\cdot} in math,
  with a FLAG comment for each paragraph or display that has one.
- **a / α** (PDF 195, 8/2/20): the denominator in "M_N tan φ / a" looks close to α even at
  600 dpi. Following the conventions, meaning decides: a, the earth's radius.
- **v / υ / ν**: v in v_H, v_E, v_N, γ_v (velocity) is Latin v. ν (water-vapour per mass,
  PDF 180-181) is Greek nu, pointed at the bottom. The m and v after div_EN on PDF 196 are light
  italic, so I wrote `m`, `v`, as ch5 does.
- **ξ** (turbulivity): Greek xi, with a bar where the page prints one (ξ̄_{G8}, ξ̄_{L8}, ξ̄_{G9}).
- **D̄** (PDF 180, 182, 195): the D's of the diffusion equations carry a bar: `\bar{D}`.
- **F upright** (PDF 193): F(θ_G), dF(θ′)/dθ′ are in roman type: `\mathrm{F}`.
- **Multiplication dot** between factors ("α_p . dp", "B . μ_leaves"): `\cdot`, as in ch5.
- **Computing forms**: "P i", "P xviii", "M ii" print the numerals in small capitals. I wrote
  them as capitals (P I, P XVIII, M II). "C.G.S." (small caps) is written in capitals.
- **Quoted paper titles** in prose and footnotes ("Supply of energy ...", "Report on Radiation
  ...", "Der Massenaustausch ...") are `articletitle`; journal and book titles are `pubtitle`.
- **Footnote marks inside quotation marks** (PDF 176, 182): the page prints the mark before the
  closing quotation mark. PreTeXt puts the `fn` after the `q` / `articletitle`. Comments mark both
  places.
- **Page ranges** printed with a long dash (355—390, 1918—1919, 56—70, 320—321): written
  `<ndash/>`.
- PDF 188, "a very small daily range — 1° C. or less": I read the spaced dash as a dash (mdash),
  not as a minus.
- PDF 180: "viâ" (italic, with circumflex, confirmed at 600 dpi) is kept.
- Hyphenation: words broken at a line end are joined ("considered", "irreversibility",
  "systematize", "thermometer"). Hyphens are kept where the entry hyphenates the word mid-line
  ("entropy-per-mass", "water-substance", "up-grade", "potential-temperature" as printed in
  each place). PDF 188 prints "upgrade" twice and PDF 185, 191 print "up-grade". Each is kept as
  printed.
- I used `<degree/>` for the degree sign in prose ("180° A", "5° C") and `^\circ` in math.

## References to other entries
- Whole entries: Chapter 2, Chapter 7 / Ch. 7, Ch. 9 (three times), Chapter 8 and the
  frontispiece (twice) are `xref`s.
- Ch. 5 targets exist in ch5.ptx and are linked: Ch. 5/5 # 9 (ch5-eq-5-9), Ch. 5/1 # 12
  (ch5-eq-12), Ch. 5/2 # 13, 14 (ch5-eq-13, -14), Ch. 5/2 # 18 (ch5-eq-18), Ch. 5/3 (ch5-sec-3).
- XREF comments for Ch. 4 and Ch. 6 (their files are still placeholders): 4/8/6, 4/10/3, 4/4 # 9,
  4/1 # 5, 4/1, 4/6 (×2), 4/5/1 # 13 (×2), 4/5/1 (×2), 4/8/0 # 2, 3, 9, 4/8/0 # 2, 4/8/0 # 3,
  4/8/0 # 9, 4/8/0 # 17 (×2), 4/8/0 # 20, 4/0, 4/8/1 # 22, 4/9/7 # 6, 4/9/8 # 8, 4/8/5 (×3),
  4/8/4 (×4), 4/7/1, 4/7/2, 4/10/3 # 3, 4/10/2, 4/8/0 (×2), 4/8/5 # 9, 4/3/# 8, 4/10/2 # 5,
  4/10/3 # 10, 4/10/1, 4/8/3 # 4, 5, 4/8/2 # 2, 4/8/0 # 15, 4/4 # 11, 12, 4/3, 4/5/2;
  6/1 # 7, 6/6 # 21, 6/7/3 # 8, 6/4 # 7, 8, 6/3 # 7, 8.
- Page references, with the section found from each page's running head: p. 40 → Ch. 4/5/0
  (PDF 58); p. 69 → Ch. 4/8/0 (PDF 87); p. 84 (×3) → Ch. 4/8/3, the table (PDF 102); p. 91 →
  Ch. 4/8/5 (PDF 109); p. 46 → Ch. 4/6, heat carried by rain (PDF 64, above the Ch. 4/7 heading);
  pp. 72 to 76 → Ch. 4/8/1 (PDF 90-94); p. 9 → Ch. 2 (PDF 27).

## Conventions to add
- Bold sans-serif run-in heads: titled `paragraphs`. Inline bold sans words: `term` for a term
  being defined, `alert` otherwise.
- Small type (a remark paragraph): a plain `p` with a comment "printed in small type".
- Computing-form numerals in small capitals: written as capitals (P I, P XVIII, M II).
- Prose sentences that carry an equation number: a numbered `md` of `\text` rows.
- Bar over D in the diffusion equations: `\bar{D}`. Upright F (PDF 193): `\mathrm{F}`.
- ν (water-vapour per mass): `\nu`; ϖ (heat brought by precipitation): `\varpi`; Ξ (rate of
  evaporation): `\Xi`; Γ (absorbed radiation): `\Gamma`.
