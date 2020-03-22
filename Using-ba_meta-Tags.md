In pre-1.5 BombSquad, the engine would locate available game scripts by importing every module it found in the game script directories and searching for bsGetAPIVersion() and bsGetGames() functions in each, which it would call to determine what the script provides. While this worked, it was a bit wasteful and could lead to problems when trying to import out-of-date scripts.

Ballistica uses a comment-based tag system to determine what a module provides. This means only the modules that get used will be imported. This should help launch times and memory usage and generally make errors easier to isolate.

This difference is also an important consideration when modding; you can no longer rely on your module always being imported when the game launches. If your module needs this sort of functionality, we can discuss adding additional ba_meta hooks to call your code at particular times and places in the game.

```python
# ba_meta export game

class MyGame(ba.Game):
  """My super awesome game type."""
```
