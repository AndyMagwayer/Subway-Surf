# Subway-Surf

## Tune obstacle pacing

[`script.js`](script.js) starts obstacles at a fixed horizontal position and moves them by a fixed step on a 20 ms timer. Spawns are scheduled independently with a random delay under four seconds. Changing the spawn delay affects spacing but not the speed of each obstacle; changing `obstaclePosition -= 10` affects movement.
