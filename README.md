# css-2new

Open [index.html](index.html) to inspect the browser exercise.

## Check the actual button font family

The `.block` in [style.css](style.css) declares a system font stack, while `.btn` sets font size and weight but no `font-family`. Native form controls can have their own user-agent font rules. Compare Computed `font-family` on the paragraph and the button before choosing a new typeface for the card. In a derivative, an explicit `font-family: inherit` on the button keeps its typography tied to the surrounding content.
