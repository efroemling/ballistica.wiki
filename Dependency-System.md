## Overview

One of the biggest changes in Ballistica as compared to earlier versions of the BombSquad engine is the dependency system. In the old system, game assets such as models and textures were bundled as simple files with the game and loaded by name at arbitrary times. This required all devices connected to a game to have all necessary assets present or else the game would error out. This made the distribution of mods especially difficult and tedious, especially considering different platforms can use different formats for textures or other assets.

To fix this situation, Ballistica introduces a dependency system which allows individual game components to declare the exact assets they require, and the game will take care of tallying and downloading all required assets (in the correct format for the device) before entering a game.

This does, however, introduce some additional complexity when writing code. The following is an example of an Actor that simply plays a sound when created.

In the old system, it would look something like this:
```python
class SoundActor(bs.Actor):
  def __init__(self):
    sound = bs.getSound('someSpecificSoundAssetName')
    bs.playSound(sound)
```

This code is simple, but if anyone in the game had not explicitly installed a 'someSpecificSoundAssetName.ogg' file, their device would simply error out of the game. That's no fun.

With the new dependency system, individual classes declare dependencies on unique globally-registered 'packages' to tell the engine what they will need, and then those dependencies (and the dependencies of those dependencies, etc.) are automatically loaded by the engine before the game is allowed to run. So the same Actor might look something like this under the new system:

```python
class SoundActor(ba.Actor):

  assets = ba.Dependency(ba.AssetPackage, 'myassetpackage@1')

  def __init__(self):
    sound = self.assets.getsound('sound1')
    ba.playsound(sound)
```


