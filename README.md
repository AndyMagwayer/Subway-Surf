# Subway-Surf


## Stop scheduling after game over

The `generateObstacles` routine in [script.js](script.js) schedules its next call with `setTimeout`, while a collision replaces the entire body. A previously scheduled call is not cancelled by that replacement. For a restart feature, explicitly own the pending spawn timeout and jump timers; otherwise detached board elements may still be updated.
