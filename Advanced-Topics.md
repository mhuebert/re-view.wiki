

### Forced updates

Views are rendered in a 'render loop' using `requestAnimationFrame`. `v/force-render` will force a component to re-render on the next animation frame, while `v/force-render!` will force an update immediately.
