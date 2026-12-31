# Subway-Surf

## Obstacle creation is separate from entering the board

The spawn function in [script.js](script.js) creates each obstacle at 800px and moves its logical position left by 10px every 20ms. The board in [index.html](index.html) is 400px wide and clips overflow. Once a positioned obstacle style is implemented, it would therefore take about 800ms at the nominal timer rate to reach the right edge after creation. Align the spawn coordinate with the actual board width if you change the layout; the independent spawn interval controls how frequently new obstacles are created.
