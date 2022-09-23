## Welcome to the BombSquad Modding guide

### Episode x:Creating a plugin 
In this first tutorial we’re going to learn how to show message on screen, which is very useful for modding and tinkering purposes.

```python
import ba

# ba_meta export plugin
class MyPlugin(ba.Plugin):
  def on_app_running(self):
    ba.screenmessage("Hello world!This is my first plugin")
```

That's it!You have created your first BombSquad plugin.

[Modding guide main page](https://github.com/efroemling/ballistica/wiki/Modding-Guide)