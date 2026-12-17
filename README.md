# Subway-Surf

## Collision geometry

[`script.js`](script.js) checks an obstacle against fixed horizontal and vertical thresholds of 60 pixels; it does not derive a hitbox from the rendered artwork. If resizing the player or obstacle in [`main.css`](main.css), verify that a visible overlap still matches the game-over trigger.
