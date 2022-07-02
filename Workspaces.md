**Workspaces** is one of the main new features in Ballistica/BombSquad 1.7. Workspaces are virtual directories associated with your game account where you can place mod scripts. These directories will then be automatically synced to any device where you sign in, allowing you to set up sets of mods that you can easily use anywhere the game runs.

## Key Features
- Easy to use. Workspaces allow you to get started writing mods using nothing but a copy of the game and a web browser.
- Flexible. More advanced modders can use the `becloud` tool to sync workspaces between their account and a computer, allowing them to use their own editors/IDEs, store their work in git, etc.
- Identical behavior on all platforms. No more learning platform-specific directories and behaviors when trying to install mods.
- A solid foundation for additional features. In the future it could be possible to automatically host cloud servers using your workspaces, easily run checks and tests on your code, or easily share workspaces with friends or the public.

## 'Hello World' Example
Let's start with the standard 'print something on the screen' tutorial. Here we go.

1) To use workspaces you will need a 'V2' game account, also called a 'Ballistica Account' or a 'BombSquad Account'. In the future, some existing account types such as 'Google Play' will be updated to support V2 features, but for now you may need to create a fresh account. Go to https://ballistica.net to create an account using an email address and password. You can then use that account to sign in on any platform (as long as you are running version 1.7.3 or newer). Unlike with old 'device accounts', you will never lose your account if you wipe or lose your device.<br>
<p align="center">
<img src="https://files.ballistica.net/images/wiki/ballistica_net_create_account.png" width="80%" height="80%" align="center">
</p>

2) Once you've created a V2 account, launch any copy of the game (version 1.7.3 or newer) and sign in with that account in the Account section.<br>
<p align="center">
<img src="https://files.ballistica.net/images/wiki/bombsquad_account.jpg" width="70%" height="70%">
</p>

3) Now that we're signed in to our shiny new V2 account in-game, let's make our workspace. Go ahead and close the game and go back to https://ballistica.net. You are probably still signed in there too with your new account, but go ahead and sign in if you are not. Once you are signed in you should see a 'workspaces' link leading to a page allowing you to manage workspaces. Go ahead and create a new workspace and set it as the active synced one for your account.
<br>
<p align="center">
<img src="https://files.ballistica.net/images/wiki/workspaces_page.png" width="70%" height="70%">
</p>

4) Now launch the game. If everything is set up correctly you should see a "Workspace1 activated" message as the game logs us in and fetches our workspace.<br><p align="center"><img src="https://files.ballistica.net/images/wiki/workspace_activated.jpg" width="70%" height="70%"></p>Success! The game is now syncing our workspace every time it launches, meaning we can edit the workspace online and simply re-launch the game to see the effects.

4) Now let's add some code to our workspace so it actually does something. Navigate to the workspace we just created and tap "Add Files/Folders" which should give us some options for things to add to the workspace.
<br><p align="center"><img src="https://files.ballistica.net/images/wiki/plugin_template.png" width="70%" height="70%"></p>Ok, let's create a plugin. Plugins are special classes that can be automatically detected and loaded by the game, which provides a convenient launching point for mods to do whatever they want to do. So look for the plugin template option, give it a name like `myplugin.py`, and hit 'create'.

5) You should now see that there is a single file in your workspace. Poke 'Edit' and let's take a look at it.
<br><p align="center"><img src="https://files.ballistica.net/images/wiki/code_editor.png" width="70%" height="70%"></p>Aaaaand here's the code for our shiny new plugin. You can see it is just a simple class that prints a message to the screen when the app reaches the 'running' state. There are also a few [ba_meta](https://github.com/efroemling/ballistica/wiki/Meta-Tag-System) tags which are used by the game to locate things like plugins.

6) Now launch the game again. You should get the same 'Workspace1 activated.' message, except this time the game should follow it up with a 'New plugin(s) found' message moments later when it finishes scanning for plugins and finds our new one. Whenever the game finds new plugins, it sets them to be active, but they will not actually run until the next time the game launches.<br><p align="center"><img src="https://files.ballistica.net/images/wiki/plugins_detected.jpg" width="70%" height="70%"></p>

7) As a side note, you can also activate or deactivate plugins from Settings->Advanced->Plugins if you want to turn individual ones off or on later (as seen below).<br><p align="center"><img src="https://files.ballistica.net/images/wiki/plugin_settings.jpg" width="70%" height="70%"></p>

8) So, now that our plugin has been detected and activated, let's restart the game one more time and see what we get...
<br><p align="center"><img src="https://files.ballistica.net/images/wiki/hello_from_plugin.jpg" width="70%" height="70%"></p>Hey look, it's our plugin!!!

Well, that's pretty much it for the basics. Now we can edit code in our workspace and re-launch the game to run it. As a test, try changing the screen-message to say something different. Press 'Save' in the editor (or the Command-S or Control-S keys) and then re-launch the game and you should see your newly edited message.

Once you've got the basics down, the next step is to actually write some fun mod code, but that will be covered elsewhere...

## Offline Editing With 'bacloud'
(under construction) 
