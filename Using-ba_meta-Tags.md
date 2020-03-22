In pre-1.5 BombSquad, the engine would locate available game scripts by importing every module it found in the game script directories and searching for bsGetAPIVersion() and bsGetGames() functions in each, which it would call to determine what the script provides. While this worked, it was a bit wasteful and could lead to problems when trying to import out-of-date scripts.

Ballistica uses a comment-based tag system to determine what a script provides. This means only the scripts that get used will be imported. This should keep launch times shorter when lots of mods are present and should generally make errors easier to isolate.

This difference is also an important consideration when modding; you can no longer rely on your module always being imported when the game launches.