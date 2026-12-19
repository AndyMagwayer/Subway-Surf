# Subway-Surf

## Distinguish the active styles from the unused file

[index.html](index.html) carries its game styles inline, including the 400 × 600 board and 50 × 50 player. It references [script.js](script.js) but does not link the sibling stylesheet. If stylesheet edits have no visible effect, start by locating the active rules in the page.
