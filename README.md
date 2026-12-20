# css-2new

## Keep the mock button separate from form submission

The sample `.btn` is a button outside a form in [index.html](index.html), and the page loads no application script. If reusing the component inside a form as a non-submit control, explicitly set `type="button"`; the styling in [style.css](style.css) does not control the form behavior.
