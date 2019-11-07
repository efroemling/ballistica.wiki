## Overview

One of the biggest changes in Ballistica as compared to earlier versions of the BombSquad engine is the dependency system. In the old system, game assets such as models and textures were bundled as simple files with the game and loaded by Python code at arbitrary times. This required all devices connected to a game to have all necessary assets present or else the game would error out. This made the distribution of mods tedious and error-prone, especially considering different platforms can use different formats for textures or other assets.

To fix this situation, Ballistica introduces a dependency system which allows individual game components to declare the exact assets they require, and the engine itself then takes care of calculating and downloading all missing assets before entering a game. Texture formats or other platform-specific differences are handled automatically.

This does, however, require some changes to asset related code. To demonstrate, the following is an example of an Actor that simply plays a sound when created.

In the old system, it would look something like this:
```python
class SoundActor(bs.Actor):

  def __init__(self):
    sound = bs.getSound('myAwesomeAssetsSound1')
    bs.playSound(sound)
```

This code is simple, but if any client in the game had not explicitly installed a 'myAwesomeAssetsSound1.ogg' file, they would simply error out of the game. That's no fun.

With the new dependency system, individual classes declare dependencies on unique globally-registered 'packages' to tell the engine what they will need, and then those dependencies (and the dependencies of those dependencies, etc.) are automatically downloaded by the engine before the game is allowed to run. So the same Actor might look something like this under the new system:

```python
class SoundActor(ba.Actor):

  assets = ba.AssetPackage('my_awesome_assets@1')  # <- Create a dependency at the type level.

  def __init__(self) -> None:
    sound = self.assets.getsound('sound1')  # <- Use the dependency at the instance level.
    ba.playsound(sound)
```

Here we declare a *type* variable called 'assets' that is pointing to a globally-registered package name ('my_awesome_assets@1' in this case). When our SoundActor is instantiated, it can assume that everything in 'my_awesome_assets@1' is available locally and can be accessed through the *instance* variable self.assets. Any clients joining our game will be made aware of these asset requirements as well and will download any missing ones before actually joining. This allows us to host modded games using custom assets that *anyone* running the game can join.

The one big side effect of the dependency system is that all classes that use dependencies are also dependencies themselves, and must be instantiated in a similar manner to 'assets' above.

So, to continue the above example, the code to create a SoundActor in a game under the old system would look something like:

```python
class MyMiniGame(bs.TeamGameActivity):

  def onBegin(self):
    sound = myMod.SoundActor()
```

In the new dependency-based world it looks like this:

```python

class MyMiniGame(ba.TeamGameActivity):
  
  sound_actor_factory = mymod.SoundActorFactory()  # <- Create a dependency at the type level.

  def on_begin(self) -> None:
    sound = self.sound_actor_factory()  # <- Use the dependency at the instance level.
```

In a way, this is not too different from old code, since some classes such as Spaz and Bomb used factory objects already; it is just standardized now for all dependency-using classes (which includes Actors, Games, Sessions, etc.).
