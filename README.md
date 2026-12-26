# Subway-Surf

## Give generated obstacles a visible box

[script.js](script.js) creates a plain `div` and adds the `obstacle` class, but the active inline style in [index.html](index.html) defines only the board and player. There is no visible obstacle rule in either that style or [main.css](main.css). If collisions appear to occur without a visible obstacle, first give the generated node a position, dimensions and visible background in an adaptation, then test the display independently of the collision logic.
