# .github mark primitive

the .github mark is the colony symbol, the letter ᑕ with its square contraction dot, as the organisation profile carries it.

## construction

the mark's own description gives its construction.

- the colony symbol: the syllabic letter ᑕ as one closed contour beside its square contraction dot, the pair read together as ᑕ
- and carried from the identity drawing into the 512 canon at ink 377

## frame

- viewbox `0 0 512 512`, one `<path id="mark">` with `fill-rule="evenodd"`, fill `#000000` in `assets/mark.svg` and `#ffffff` in `assets/mark-dark.svg`
- ink box `377 x 326.9`, centred on `(256, 256)`
- 2 closed subpaths in lowercase relative commands

## canon wrapper

- the drawing was carried from its `0 0 1024 1024` frame by a uniform scale of `0.50672` and a translation, so the longer side of its ink is 377 and its box centres on `(256, 256)`
- an overlay of the carried original and the new path agrees at iou `1.00000`, with no pixel differing by more than 32 levels

## checks

- resvg renders the mark at 512, 64 and 32 px on `#ffffff` and `#000000`
- evenodd and nonzero renders match pixel for pixel
- the dark file differs from the light file in its fill value alone
