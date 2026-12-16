# css-2new

## What to look for in DevTools

In [style.css](style.css), `.block` has a fixed 486px width and 20px outer margins. Expect horizontal overflow on a 375px viewport. Also, `.text` declares `font-style: 14px`; that is invalid and does not set its font size. Compare the declaration with the browser’s computed `font-size` while inspecting the paragraph in [index.html](index.html).
