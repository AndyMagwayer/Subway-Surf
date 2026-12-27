# Subway-Surf

## Reset the jump coordinate before a second jump

The `jump()` routine in [script.js](script.js) stores `position` outside the function. Its descending interval sets `isJumping = false` when the counter reaches zero but then still applies arithmetic to `position` and updates `style.bottom`. It never explicitly restores the initial zero. Test two successive jumps and verify that the second starts from the same baseline; a future fix should snap the player back to the ground and return immediately when the descent ends.
