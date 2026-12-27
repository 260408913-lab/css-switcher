# CSS Stylesheet Switcher

A single-page HTML5/CSS3 assignment (`index.html`) that switches between two layouts (`styleA.css` and `styleB.css`) with no JavaScript or external libraries.

## File Organization
- `index.html` — Semantic container with six `.box` elements (`A`–`F`) and a single `<link rel="stylesheet">` tag.
- `styleA.css` — Flexbox column layout (`justify-content: space-between`) with alternating `#dfe1e7`/`#eeeff2` boxes, `100px × 100px` sizing, top `#687291` rule, and a `4px` black-bordered final box.
- `styleB.css` — Non-wrapping horizontal `inline-block` row (`white-space: nowrap`) with `10px` dotted `#D0D0FF` left borders, `10px` inner padding, hover styling (`yellow` / `goldenrod` / `pointer`), and a `position: fixed` bottom-right final box.

## Challenges Faced
- Preventing Flexbox items in `styleA.css` from shrinking or overlapping on short viewports required `flex-shrink: 0` and `min-height: 100vh`.
- Keeping boxes `A`–`E` on one line in `styleB.css` while pinning `F` to the viewport corner required `white-space: nowrap` on the container and `position: fixed` on `.box:last-child`.