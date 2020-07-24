Note: versions listed here are for the Ballistica engine, but there will be corresponding BombSquad releases for each.

# Ballistica 1.5 (done!)
Currently being slowly rolled out (and bug-fixed as needed).

### Goals:
- Transitioning all existing BombSquad 1.4 functionality to the Ballistica codebase, and squishing the inevitable resulting bugs. (see [Ballistica vs. Original BombSquad](https://github.com/efroemling/ballistica/wiki/Python-Overview#ballistica-vs-original-bombsquad))
- Though some of the script layer refactoring is still incomplete and there are a number of rough edges, things should be 'frozen' for now and made shippable, simply to remove the ongoing burden of maintaining parallel 1.4 and 1.5 branches. Later versions (namely 1.8) will focus on the remaining script layer reorganization.

Note that if you are a mod developer, you may want to instruct your players to freeze their installations and avoid updating to 1.5 for now so that your mods continue to work. You are also more than welcome to port your mods to work with 1.5, though I expect that APIs will still be shifting around significantly until 1.8, so you need to be prepared for this if you choose to do start porting now.

# Ballistica 1.6 (in progress)
This relatively minor update will be released as soon as possible after the 1.5 release.

### Goals:
- Adding in a basic 'host in the cloud' feature allowing anyone to spin up a private game online which friends can join. This is intended to replace the 'Google Play' connection option which was recently [discontinued](https://support.google.com/googleplay/android-developer/answer/9469745) and should allow friends to easily play together online while 2.0 is still in development.
- Fixes for any bugs discovered since 1.5.

# Ballistica 1.7
This version will center on one major feature. I was going to ship this in 1.5.0, but I need a bit more time to finish it and I don't want to keep pushing 1.5 back.

- [New dependency system with asset-packages](https://github.com/efroemling/ballistica/wiki/Dependency-System), allowing modders (and myself) to distribute their work automatically. I've been somewhat avoiding adding new maps/characters/etc. to the game for a while to keep the install size small, but this will no longer be an issue after this release as things can be downloaded dynamically.

# Ballistica 1.8
This version can complete much of the modernization work started in 1.5 in order to stabilize the APIs and prepare for the 2.0 release.

### Goals:
- Finish separating the [ba](https://github.com/efroemling/ballistica/wiki/Python-Overview#ba) and [bastd](https://github.com/efroemling/ballistica/wiki/Python-Overview#bastd) packages to give modders a much cleaner, more organized system to work with.
- Finish adding type safety to the places where it is still missing, including node attributes, custom mini-game classes, game configs, custom player data, resources, etc.
- Hopefully a proper UI API (classes instead of giant ugly monolithic functions).
- Miscellaneous other API cleanup and simplification.
- In general, the API should be decently stabilized for modding purposes at this point. Any modders holding off on upgrading from 1.4 might find this to be a good time to jump in whole-heartedly.

# Ballistica 2.0
Once 1.8 has stabilized, the focus will shift to 2.0, which introduces big user-facing changes built on this new foundation. Significant progress has already been made on some of these goals (cloud server code, net play code) but it has been set aside for the moment in the interest of getting 1.5 out the door. 

### Goals:
- New online-centric play mode with secure cloud based servers, squads, matchmaking, ranked multiplayer, etc. (while still keeping classic modes intact)
- Modding functionality allowing scripts to be uploaded and played worldwide in cloud games (in a secure fashion).
- Additional official platform support such as iOS, Apple TV, Steam, and Switch.
- Netplay code improvements to reduce perceived lag and bandwidth usage (depending on how necessary this is after cloud servers are working).

