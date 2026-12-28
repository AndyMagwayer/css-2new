# css-2new

Open [index.html](index.html) to inspect the browser exercise.

## Check unbroken text inside the card

The 486px `.block` in [style.css](style.css) uses border-box sizing with 50px horizontal padding and 3px borders, leaving 380px for the text. Its default wrapping works for the sample Russian prose in [index.html](index.html), but a long unbroken reference can extend past that area. Test a long identifier or URL before reusing the card; if needed, add intentional overflow wrapping rather than widening the component.
