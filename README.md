# css-2new

Open [index.html](index.html) alongside its stylesheet to inspect the demo.

## Check vertical spacing when changing the copy

The `.block` rule in [style.css](style.css) adds 186px padding above and below its content, independently of the 25px heading and 30px paragraph bottom margins. The card also contains a 3px border. If adding a longer paragraph, inspect the box model before reducing line height: 372px of vertical padding remains constant even as the text wraps. There is no fixed card height, so the box grows with the content.
