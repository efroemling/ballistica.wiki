# Welcome to the BombSquad Modding guide

## Episode x:Creating a plugin 
In this tutorial we’re going to learn how to create a plugin

First, import the ba package
```python
import ba
```

Secondly, we create the class MyPlugin with the base class [ba.Plugin](https://docs.ballistica.net/api7/ba.html#Plugin). Don't forget about # ba_meta export plugin
```python
# ba_meta export plugin
class MyPlugin(ba.Plugin):
  def on_app_running(self):
    ba.screenmessage("Hello world!This is my first plugin")
```

In this case, we override the method [on_app_running](https://docs.ballistica.net/api7/ba.html#Plugin.on_app_running). It's called when Bombsquad starts.

```python
import ba

# ba_meta export plugin
class MyPlugin(ba.Plugin):
  def on_app_running(self):
    ba.screenmessage("Hello world!This is my first plugin")
```

That's it! You have created your first BombSquad plugin.

[Modding guide main page](https://github.com/efroemling/ballistica/wiki/Modding-Guide)