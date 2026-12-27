# Notes: Guiding signs (printed p. x, PDF 14)

## What was done
- Pass 1: read PDF 14 (the whole entry; PDF 15 begins Contents). Manifest written.
- Pass 2: prose from the OCR, checked against the page image and a zoom of item (iii)
  (the # signs and "9/12/3 # 16"). The OCR's stray "_" before "different" in item (iv) is a
  speck on the page, not text. "that :—" is set as "that:" + `<mdash/>` (the space before
  the colon is typography).
- Pass 3: `./scan validate` clean; every reference has its target.

## Counts
Displays on PDF 14: 0 (file: 0). Figures 0, footnotes 0. One list of four items.

## Judgments for the reviewer (all PDF 14)
- Items (i)–(iv) are an `ol` with `marker="(i)"`, so the build prints the same lower-roman
  bracketed labels.
- "Ch. XII" links to `ch12` with custom text "XII", keeping the printed "Ch.".
- "(Ch. 9/12/3)", "Chapter IX" and "(Ch. 9/12/3 # 16)" illustrate the notation and are not
  references to a particular place, so they are not linked (a comment in the source says so).
- "#" is typed as a plain character in text.

## Unsettled
Nothing.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- Possible rule: the book's cross-reference notation "(Ch. 9/12/3 # 16)" is kept in text as
  printed, with "#" as a plain character and a space on each side of it.
