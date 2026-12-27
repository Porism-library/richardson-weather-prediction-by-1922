# Notes: frontispiece (PDF 8)

## What was done
- Read the page image and zooms of the caption, the map's margins and its station names.
  The OCR text layer of the map is useless (survey says so too); the caption's OCR was
  checked word by word against a zoom.
- Cropped the map (PDF 8, box 50, 47, 448, 557 pt) to `assets/frontispiece-figure-1`,
  margins checked at the corners: the full ruled frame is in, the caption is not.
- Wrote `source/entries/frontispiece.ptx`: the image with a `description`, then the caption
  as a paragraph.
- `./scan validate`: clean; every reference has its target.

## Judgments for the reviewer (all PDF 8)
1. **Image, not figure.** PreTeXt allows no `figure` in a `preface` (schema error), so the
   plate is a bare `image` (`frontispiece-map`) followed by the caption as a `p`
   (`frontispiece-caption`). The caption is therefore set as body text rather than as a
   caption, and the plate gets no number (the original has none either).
2. **Title.** The plate prints no heading; the survey's title is kept, with a comment saying so.
3. **"arrange-/ment"** at a line end is joined to "arrangement", as the caption prints the
   word unbroken in its first line.
4. **Page references.** "page 9" → `<!-- XREF: ch2, page 9 (PDF 27), ... -->`. On that page
   the relevant passage is the paragraph on "the advantage of the chessboard pattern"
   (ch2.ptx has no xml:id on that paragraph; the reference could also be read as the whole
   page). "p. 184" → `<!-- XREF: ch9, Ch. 9/1, page 184 (PDF 202), map of points ... -->`;
   that map is an unnumbered figure in Ch. 9/1, not yet transcribed.
5. **"Chapters 3 and 7"** are `xref`s to `ch3` and `ch7` with the printed numbers as text.
6. **Specks.** A cluster of dots in the left margin beside the first lines of the caption
   (and over "arrangement", "atmosphere", "shaded") is damage to the copy, not print; ignored.
7. **Description.** Written from the image. Station names read from 300-dpi zooms; a few
   are broken in print and read by their sense ("Aurignac", with damaged r/i; "Skiby").
   The "W"/"E" on the top-row longitudes is printed only on "2°W"; the description's
   "16° 3′ 45″ west to 26° 7′ 30″ east" is my reading of the sequence, not printed words.
   The map's labels are not transcribed as text outside the description.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- A plate in front matter (inside `preface`) is a bare `image` with its caption as the next
  `p`, since `preface` admits no `figure`.
