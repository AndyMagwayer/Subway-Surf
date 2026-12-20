# Subway-Surf

## Obstacle cleanup in long sessions

[script.js](script.js) moves individual obstacle elements on a timer. The collision branch clears that obstacle's interval, but there is no equivalent removal or timer cleanup when the obstacle has passed the player. If extending the demo to long sessions, test the number of live obstacle nodes rather than only game-over behavior.
