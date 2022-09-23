# Welcome to the BombSquad Modding guide

Here you can learn about how to tweak the game or add your own mini-games, characters, maps, etc.  Enjoy!

If you are coming from the new BombSquad 1.7 release, check out the [Workspaces guide](https://github.com/efroemling/ballistica/wiki/Workspaces).
Workspaces are one of the fancy new features in the 1.7 update and make it much easier to get started with game modding.

Also, hop on the official [Discord Server](https://ballistica.net/discord) and meet some fellow community members and modders (and myself).

**Alright let’s do this.  Its time to mod the squad.**

What you’ll need:
* BombSquad version 1.7 or newer (the version number is visible at the bottom right of the screen when you launch the game) Grab an update from the Mac/OUYA/etc app store if you’re out of date.
* Python scripting knowledge.  BombSquad’s game logic is written in Python, so you’ll need to be familiar with the language. It’s pretty nifty and useful outside of the game too; go to python.org to learn about it.  BombSquad uses Python 3.9.


### Episode 1
In this first tutorial we’re going to learn how to show message on screen, which is very useful for modding and tinkering purposes.

***

```
import ba

# ba_meta export plugin
class MyPlugin(ba.plugin):
  def on_app_running(self):
    ba.screenmessage("This is my first plugin")
```

***

That's it!You have created your first BombSquad plugin.

More episodes comming soon.
Enjoy :)