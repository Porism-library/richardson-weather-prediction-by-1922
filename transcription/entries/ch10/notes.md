# Notes: Ch. X, Smoothing the initial data (ch10)

PDF 232-234, printed pp. 214-216. Whole entry transcribed, from the chapter heading to the
end of the text on PDF 234 (the rest of that page is blank; Ch. XI starts on PDF 235).
`./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read the three page images with the OCR beside them; wrote `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images; all
  mathematics and footnotes read from zooms (PDF 233 at 211 dpi, the ∂f₁/∂h and the f_n
  line end at 600 dpi).
- Pass 3: `./scan validate` on the whole book, clean.

Displays: PDF 232 none, PDF 233 three, PDF 234 none; the file has three `md`.
Footnotes: six (2 on PDF 232, 3 on PDF 233, 1 on PDF 234).

## Structure (judgments)

- The lettered run-in heads A-E ("A. **Space Means.**", bold) are `paragraphs` with the
  letter kept in the title ("A. Space Means"), ids `ch10-A` ... `ch10-E`. Each runs to the
  next lettered head; B carries over the page break and includes the paragraph "The
  advantage of this scheme over A ..."; C includes the "Either there is a boundary ..."
  and "The solution of such problems ..." paragraphs. PDF 232-234.
- The text's references to them ("over A", "than C, D, E", "The method C") are `xref`s with
  `text="custom"` and the printed letter. PDF 233.
- The list (i)-(iv) is `ol marker="(i)"`. PDF 232.
- The fraction 400×10³/(10×3600) = 11 is set within the text line ("tinued for ... = 11
  hours."), not on a line of its own, so it is inline `<m>`. PDF 233.

## References

- "Ch. 11/4" → `<!-- XREF: ch11, 11/4 -->` (PDF 232).
- "Ch. 9/3" → `<!-- XREF: ch9, 9/3 -->` (PDF 232).
- "Ch. 7" → `xref` to `ch7` (PDF 233).
- Footnote "See p. 3 above." → `xref` to `ch1-jury` (the list item defining "jury"
  problems on p. 3, PDF 21), link text "p. 3". The note concerns both "jury" and
  "marching" problems, which are items (i) and (ii) of that list; the reviewer may prefer
  the list as a whole, which has no id in ch1. PDF 233.

## Footnote mark printed twice

On PDF 233 the mark * stands after "a “jury” problem" and again after "a “marching”
problem", with one footnote ("See p. 3 above."). The note is attached to the first mark;
the second is recorded in a comment.

## Faint marks and specks (no question raised)

- PDF 232, (iv): a speck after the † of "Dobson†"; not transcribed.
- PDF 232, (i): a dot before "(i)"; speck, not transcribed.
- PDF 233, C: a stroke under "the" in "the observations" and an accent-like speck over
  "a" in "a mean": specks, not transcribed.
- PDF 234: the OCR gives "f," after "approach gradually to f_n"; the 600-dpi zoom shows
  no comma, so none is transcribed.

## OCR errors corrected (not the printer's)

"datwn" → "datum" (PDF 232); "Q. J. 2. Met. Soc." → "Q. J. R. Met. Soc." (PDF 232);
math garbled throughout PDF 233-234, read from the image.

## Notation choices

- div_EN and curl: `\operatorname{div}_{EN}`, `\operatorname{curl}`, upright as printed.
- Bold m (momentum per volume vector): `\mathbf{m}` (Clarendon convention). m_E, m_N
  italic, not bold.
- ∇²_EN: printed with the superscript 2 and the subscript EN staggered (subscript set
  slightly after the 2). Written `\nabla^2_{EN}`, the plain form (clarity rule). PDF 233.
- The displays m_E + ∂f₁/∂e, m_N + ∂f₁/∂n are two expressions on one line separated by a
  comma; kept as one `mrow` with `\quad`. PDF 233.
- "∇²_EN f₁ = a given function of position": only the left side and = are math.

## Looks wrong in the original

Nothing found.

## Renumbered divisions

None. A-E are unnumbered `paragraphs`, and each keeps its printed letter in its title.

## Conventions to add

- Lettered run-in paragraph heads in a chapter without sections ("A. Space Means."):
  `paragraphs` with the letter in the title, cited by `xref text="custom"`.
- `\operatorname{div}`, `\operatorname{curl}` for the upright operator names.

No macros were added to `source/main.ptx`. No figures.
