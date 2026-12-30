# ch4-figure-1: notes on the redraw

**Measured**
- Upper panel grid: x = 168.5 (0 microns) to 1231.5 (60), verticals every ~177.2 units;
  y = 1100.8 (0) to 1810.5 (40), horizontals every ~177.4. The line at 10 is broken where
  the label "210" is printed (x 357 to 426), as in the scan.
- The four lower panels are each about 177 units high (0 to 100 per cent). Their rules
  sag 3 to 4 units from left to right in the scan (probably the page was a little skewed),
  so each panel's frame is a closed polygon with slightly sloping top and bottom.
- Radiator curve: traced from zooms (rising branch and peak) and from column samples
  (falling branch, x > 560). Knots on the falling branch were thinned to stop the spline
  wobbling.
- CO2: a dashed band (dash about 18, gap about 11) from ~376 to ~469, peaking at ~732
  (about 92 per cent). H2O: a solid broken line (rise, flat top at ~95 per cent, fall to
  zero, run along the zero line from 9 to 11.5 microns, rise), then a finer dashed line up
  to ~473 ending in two dots near the top. I drew the end as part of the dashed spline,
  not as separate dots. Ozone: a small filled peak at the 10-micron line, ~10 units high.

**Fixed by the text**
- The 11 dots are at 14·6 microns (x = 427.2). Their heights come from the Table's
  per-day values (42·8 … 7·8), not from the scan, which differs by up to ~6 units for
  240 and ~4 for 290/230/220. The curve passes through the 270 dot (29·2), as the text
  says it is the curve for 270 A.

**Left out / unsettled**
- The pencil note at the top left ("cal/day/cm²", a reader's handwriting), show-through
  from the other side of the page, and specks of dirt (near "RADIATOR" and between 50 and
  60) are not part of the print. I left them out.
- The left third of the scan is grey (gutter shadow). The overlay counts it as ink, so it
  shows red all over there and is no use for judging the rising branch of the curve or
  the H2O curve. These were placed from zooms only.
- Plain-text labels ignored `alignment` in this PreFigure build, so every label is set
  in `<m>` with `\text{}`. The rotated left labels use `rotate="90"`. Their positions were
  matched by eye after building.
