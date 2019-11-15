One of the biggest changes in Ballistica as compared to the old BombSquad engine is the dependency system. In the old engine, game assets such as models and textures were bundled as simple files with the game and loaded by Python code at arbitrary times. This required every client connected to a game to have all necessary assets present or else the client would error out. This made the distribution of mods tedious and error-prone, especially considering different platforms can use different formats for textures or other assets.

To fix this situation, Ballistica introduces a dependency system which allows individual game components to declare the exact assets they require, with the engine itself then taking care of resolving and downloading all missing assets before entering a game. Texture formats or other platform-specific differences are handled automatically.

This does, however, require some changes to asset related code. To demonstrate, the following is an example of an Actor that simply plays a sound when created.

In the old system, it would look something like this:
```python
class SoundActor(bs.Actor):

  def __init__(self):
    sound = bs.getSound('myAwesomeAssetsSound1')
    bs.playSound(sound)
```

This code is simple, but if any connected player had not explicitly installed a 'myAwesomeAssetsSound1.ogg' file, their client would error out of the game. That's no fun.

With the new dependency system, 'ba.DependencyComponent' classes can be used to define dynamic asset dependencies. So the same Actor might look something like this under the new system:

```python
class SoundActor(ba.Actor):

  def __init__(self, sound: ba.Sound):
    ba.playsound(sound)


class SoundActorFactory(ba.DependencyComponent):

  my_assets = ba.AssetPackageDependency('my_awesome_assets@1')  # <- Create a dependency.

  def __init__(self) -> None:
    self.sound = self.my_assets.getsound('sound1')  # <- Use the dependency.

  def newsound(self) -> SoundActor:
    return SoundActor(sound=self.sound)
```

Here we define the Actor class as well as a 'factory' class which is a ba.DependencyComponent containing its own sub-dependencies (a specific cloud-defined set of assets in this case). Note that we *declare* dependencies at the class level (my_assets = XXX) but *use* them at the instance level (YYY = self.my_assets.ZZZ). The engine will ensure all sub-dependencies of a ba.DependencyComponent have been made available before it can be instantiated.

The one big side effect of the dependency system is that all classes that use dependencies are also dependencies themselves, and must be instantiated in a particular manner similar to 'my_assets' above.

So, to continue the above example, the code to create SoundActors in a game under the old system would look something like:

```python
class MyMiniGame(bs.TeamGameActivity):

  def onBegin(self):
    sound = myMod.SoundActor()
```

In the new dependency-based world it looks like this:

```python

class MyMiniGame(ba.TeamGameActivity):
  
  soundfactory = ba.Dependency(mymod.SoundActorFactory)  # <- Create a dependency.

  def on_begin(self) -> None:
    sound = self.soundfactory.newsound()  # <- Use the dependency.
```

In a way, this is not too different from old code, since some classes such as Spaz and Bomb incorporated factory objects already; it is just more standardized and universal now.
