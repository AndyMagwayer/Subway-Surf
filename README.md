# Subway-Surf

## Align collision checks with the centered player's position

The player in [index.html](index.html) is centered horizontally using `left: 50%` in a 400px game board. The obstacle collision in [script.js](script.js) instead checks obstacle position between 0 and 60 pixels from the left edge. A future geometry fix should derive overlap from both rendered hitboxes, accounting for their horizontal offsets rather than assuming the player is near the left edge.
