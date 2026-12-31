# css-2new

Open [index.html](index.html) to inspect the browser exercise.

## Measure paragraph leading explicitly in a typography variant

[style.css](style.css) sets a system-font stack on `.block` but supplies no explicit `line-height` on `.text` or `.title`. The browser computes normal line height using the actual chosen font, and the sample Russian paragraph in [index.html](index.html) can wrap differently across systems. In a derivative where the card must match a design with multiple lines, specify a unitless paragraph leading and check two or three lines at the same width rather than adjusting its external bottom margin.
