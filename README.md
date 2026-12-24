# Subway-Surf

## Check the jump's vertical direction

[script.js](script.js) subtracts 30 from `position` in the upward interval, then adds 5 during descent, while `#player` uses CSS `bottom` in [index.html](index.html). Increasing `bottom` moves the player upward; negative values move it below the starting edge. Use the visible position in DevTools after pressing Space to diagnose inverted movement before tuning gravity.
