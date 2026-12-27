# Notes: ch3, Chapter III, The choice of coordinate differences

Printed pages 16-20, PDF 34-38. The whole entry is transcribed, from the chapter heading
(PDF 34) to the end of the Postscript (PDF 38); Chapter IV begins on PDF 39.

## What was done

- Pass 1: read every page image beside `./scan pagetext 34 38`; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; all
  mathematics read from zooms (300-600 dpi): the three derivative substitutions (PDF 35),
  the cost formulas (PDF 36; exponents confirmed at 600 dpi: An³, Bn⁴, n² in the prose),
  2⁷ = 128 … (PDF 37), the inline 142/200 = √(1/2) (PDF 37).
- Pass 3: `./scan validate` is clean, every reference has its target.

Counts: 7 sections (Ch. 3/1-3/7), 1 titled `paragraphs` (Postscript), 4 footnotes,
7 unnumbered displays (PDF 35: 3, PDF 36: 3, PDF 37: 1; PDF 34 and 38: none), matching the
pages. No figures, tables, theorem-like blocks or numbered equations. No macros added.

## Renumbered divisions

None. PreTeXt numbers the sections 3.1-3.7, which matches the printed Ch. 3/1-3/7.

## Cross-references

- "Ch. 7" (PDF 36, 37 twice) and "Ch. 9" (PDF 37 twice): `xref` to `ch7` / `ch9` with
  `text="custom"` and the printed words.
- "frontispiece" (PDF 38): `xref` to `frontispiece` with the printed word.
- "Ch. 4/8" (PDF 38): printed text with `<!-- XREF: ch4, Ch. 4/8 -->`.
- "the introductory example" (PDF 36) is a description, not a printed reference; left as words.

## Judgments for the reviewer

- **Postscript** (PDF 38): bold sans-serif run-in head "Postscript:", set off from Ch. 3/7
  by a wide space and concerning the whole chapter. It is a titled `paragraphs` at the
  end of section 3/7, since a chapter `conclusion` cannot hold `paragraphs`. PreTeXt prints
  its title with a period, not the printed colon.
- **Footnote 1** (PDF 34): "Geophys. Mem. v.; … Geophys. Mem. II." The numerals are in small
  type, and small-capital V and lowercase v look the same. I read both as small-capital
  volume numerals and wrote them "V." and "II.". Check the first one: it may be a
  lowercase "v.".
- **Dashes in ranges**: "Jan.—June 1918" (PDF 34) and "pp. 41—50" (PDF 34) are printed
  with a long dash. Both are written `<ndash/>`, as ranges, under "plain, standard rendering".
- **Section titles** are printed in capitals. They are written in sentence case, as the
  survey writes the chapter title.
- **Opening paragraph** (PDF 34) goes in the chapter's `introduction`. Its first word is
  in small capitals ("THE"), written "The".
- **"on approaching"** (PDF 37, line 8 of Ch. 3/5): at 600 dpi a short dash sits at the
  baseline between "on" and "approaching", below where a hyphen would be. I read it as a
  stray mark and wrote "on approaching" (comment in the source).
- "due to replacing" (PDF 34): the OCR's comma after "to" is a speck below the baseline (600 dpi).
- **Speck after a display** (PDF 35, the third display): a faint dot sits above and right of
  the closing full stop. Read as a speck (comment in the source).
- "rearranged" (PDF 34) is hyphenated at a line end ("re- / arranged") and written closed up;
  the entry has no other occurrence.
- Inline products "56 × (100 km)²", "200 × 200 km" and "313·09 km east × 200 km north"
  are written as mathematics for the numbers and the times sign, with the units in text
  (inside `\text` in the first, where the unit is under the square).
- The italic sentence "the errors would be inversely as the square root of the cost of
  computing alone." (PDF 36) is `<em>`. The full stop is put inside it, because it looks
  italic on the page.
- "Daily Weather Report of Meteor. Office" (PDF 34, italic) is `pubtitle`. So are the journal
  titles in the footnotes (Geophys. Mem., Q. J. R. Met. Soc., Phil. Trans.).

## Letters

- ψ (PDF 36, "Analytically ψ would be an independent variable"): clearly ψ on a zoom
  (gravity potential).
- ϕ written `\phi` and ρ `\rho` (PDF 35, "−gρ ∂A/∂p"), as conventions.md says. No
  Latin/Greek letter in this entry was left unsettled.

## Conventions followed

- Raised decimal point: `·` in text (10·5 km, 2·0, 4·2, 7·2, 11·8, 313·09), `{\cdot}` in
  mathematics (45″·0, 0·0490874), per conventions.md (that rule is still marked unsettled).
- Degree signs in text are `<degree/>`; in mathematics `^\circ`.

## Conventions to add

- Degree sign in prose: `<degree/>` (validation warns on the Unicode °); in mathematics
  `^\circ`, minutes and seconds as `'` and `''`.
- Apostrophes are the keyboard `'` (validation warns on U+2019).
- References to a whole chapter printed "Ch. 7": `xref` with `text="custom"` and the printed
  words, so the book keeps "Ch." in place of PreTeXt's "Chapter".

## Looks wrong in the original

Nothing confirmed.

## Unreadable

Nothing.
