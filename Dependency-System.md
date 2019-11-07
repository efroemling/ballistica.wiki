## Overview

One of the biggest changes in Ballistica as compared to earlier versions of the BombSquad engine is the dependency system. In the old system, game assets such as models and textures were bundled as simple files with the game and loaded by name at arbitrary times. This required all devices connected to a game to have all necessary assets present or else the game would error out. This made the distribution of mods especially difficult and tedious, especially considering different platforms can use different formats for textures or other assets.

To fix this situation, Ballistica introduces a dependency system which allows individual game components to declare the exact assets they require, and the game will take care of downloading those exact assets (in the correct format for the running platform).

