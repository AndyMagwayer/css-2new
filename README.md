# css-2new

Open [index.html](index.html) to inspect this browser exercise.

## Keep the nonfunctional sample distinct from disabled state

The `.btn` in [index.html](index.html) has no disabled attribute; in [style.css](style.css) its appearance is defined regardless of state, with no separate disabled styling. For a card variant where the action is unavailable, use the native `disabled` attribute and style `.btn:disabled` so the visual state matches the actual control behavior. Test with keyboard focus and click; simply changing the tan color will not disable a button.
