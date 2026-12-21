# css-2new

## Preserve intentional casing when localizing

The button in [index.html](index.html) uses mixed-case source text, but `.btn` in [style.css](style.css) renders it with `text-transform: uppercase`. If translated copy includes a case-sensitive acronym or brand, inspect the rendered label and override that visual casing rather than changing the underlying translated string.
