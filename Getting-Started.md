This repository contains not only sources for the game, but also an environment for automatically downloading and running game binaries, type-checking and formatting code, and other handy functionality.

# Preparing Your Environment
You will need an up-to-date Mac, Windows, or Linux machine to work with Ballistica. On Android, you will need a high speed phone with 3 gb of free space. You will also need a basic understanding of a Unix command line. Per-platform details as follows:

### Mac
* You should be running the latest macOS and XCode releases, as that's what I am building/testing against.
* Prebuilt components are linked against libraries from [Homebrew](https://brew.sh), so you will need that too.
  * On Intel Macs, install homebrew to the standard /usr/local location using the instructions at https://brew.sh.
  * On Apple Silicon, homebrew's standard install location is /opt/homebrew. You can install there via the instructions found [here](https://docs.brew.sh/Installation#untar-anywhere), namely `mkdir /opt/homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C /opt/homebrew`. Note that (as of November 2020) homebrew is [not yet officially supported on Apple Silicon](https://github.com/Homebrew/brew/issues/7857), but it should be working well enough for our needs.
  * Make sure homebrew binaries are available in your PATH. (running `which brew` should show you a valid binary path). On Arm Macs you may need to add something like this to your .zshrc: `export PATH=/opt/homebrew/bin:$PATH`

* To install necessary dependencies, run `brew install libogg libvorbis sdl2 python@3.8 cmake`
* You will need `python3.8` available in your PATH (try running `which python3.8`). It may not be there if homebrew's default python is a newer version (try `python3 --version` to see what you have).  See [this post](https://discourse.brew.sh/t/how-to-default-python-3-8-on-my-mac-using-homebrew/7050/2) for a clean way to get python3.8 into your path in that case. In a nutshell, it involves adding the following line to your .zshrc file:
  * Intel: `export PATH="/usr/local/opt/python@3.8/bin:$PATH"`
  * Apple Silicon: `export PATH="/opt/homebrew/opt/python@3.8/bin/$PATH"`

### Linux
* Linux prefab binaries are built on Ubuntu 20.04 for x86-64, so you will need that or something newer/similar. My current plan is to always build the game on the latest Ubuntu LTS release and the newest version of Python available on that release (currently 3.8).
* To install necessary dependencies, run `sudo apt update && sudo apt dist-upgrade && sudo apt install python3-pip libopenal-dev libsdl2-dev libvorbis-dev cmake clang-format`

### Windows
* The workflow in Windows involves the same Unix tools as on Mac & Linux, but run through [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about) which is available in Windows 10. Follow the instructions to install WSL, and then install the Ubuntu 20.04 LTS distro. You should now be able to bring up a Linux terminal from Windows and run Unix commands such as `ls`.
* Note that as of Windows 10 build 2004 (released spring 2020) WSL version 2 is available which runs MUCH faster for our purposes. Follow your instructions [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to upgrade your setup if you'd like (though everything should still work under WSL 1).
* To install necessary dependencies, run `sudo apt update && sudo apt dist-upgrade && sudo apt install python3-pip cmake`

### Android
* Download Termux from Play Store. Open Termux and type `apt update && apt upgrade`. 
* For **Non-rooted** phones:
  * After this type `pkg install proot && pkg install proot-distro`, after this type `proot-distro install ubuntu`.
  * Now type `proot-distro login ubuntu`. This will be your workspace.
  * Now type `apt-get install software-properties-common`. Now type `add-apt-repository ppa:deadsnakes/ppa.`
  * Now type `apt update && apt dist-upgrade && apt install python3-pip libopenal-dev libsdl2-dev libvorbis-dev cmake git`
* For **Rooted** Phones:
  * After this type `apt-get install software-properties-common`. Now type `add-apt-repository ppa:deadsnakes/ppa.`
  * Now type `sudo apt update && sudo apt dist-upgrade && sudo apt install python3-pip libopenal-dev libsdl2-dev libvorbis-dev cmake git`.
* Note: at this time, there are no 'prefab' targets to build Android versions of the game (this may be added in time), but most other pipeline functionality such as formatting and checking code should work.


### Wrapping Up
* At this point, no matter the platform, you should have a working Unix terminal, and typing `which python3.8` should show you the path to a working Python binary.
* Clone the Ballistica repo: `git clone https://github.com/efroemling/ballistica.git` (or with ssh: `git clone git@github.com:efroemling/ballistica.git`)
* Now `cd ballistica` to jump into the project root. Tools and commands should always be run from the project root unless they state otherwise.
* Lastly, you'll need to install a few Python modules used by the game and tools. To list them, run `tools/pcommand list_pip_reqs`. To install them, run `tools/pcommand install_pip_reqs`
* You should now be ready to go 👍.

# Basics
* Most high level functionality is contained in the Makefile at the project root. Run `make help` or simply `make` to print a list of available targets that can be run along with short descriptions for them.

# Building/Running
* To run the game, type `make prefab-debug`. This should download any required asset files and prebuilt binaries for the current platform and then build and launch the game.
* You can edit game scripts under assets/src/ba_data/python and then run the same command again to see your changes.
* You can use targets such as 'prefab-debug-build' to build the game without running it.
* To build for a platform other than the one you are running on, you can use targets such as 'prefab-windows-debug-build'. Run `make help` or look at the Makefile to see all the options under the 'Prefab' section.
* Debug builds contain extra code to check for errors, so it is a good idea to use them while editing scripts. They run significantly slower than release builds, however. To run an optimized, full-speed version of the game, do: `make prefab-release`.
* On certain platforms you can compile most of the game from source instead of using prebuilt binaries if you'd like. See [this post](https://github.com/efroemling/ballistica/wiki/Native-Layer-Overview) for details.

# Formatting
* Type `make format` to run auto-formatting on all code in the project. This can take a while the first time but should be much faster on subsequent runs (it only visits files that have changed since the last run).

# Checking
* Type `make check` to run all type-checks and lint-checks on your code. This may take a while the first time you run it but should be faster on subsequent runs. You can also run checks individually via commands such as `make mypy` or `make pylint` (run `make help` and look at the "Checking" section to see what is available)
* All Python code in Ballistica is set up to use [Mypy](http://mypy-lang.org), which adds type-checking to Python code. Type checking is completely optional and you are free to ignore it for your own mods, but any code submitted to the Ballistica project must be type checked. I have found it makes the codebase much more maintainable and less fragile overall. Mypy tends to run very fast, so running `make mypy` often while working can be handy (or working with an editor/IDE that has it integrated).
* All Python code in Ballistica is also set to use [Pylint](https://www.pylint.org), which helps enforce good coding standards and provides some additional type safety via its own introspection. Like Mypy, this is completely optional for your own mods but any code being submitted upstream to Ballistica must pass Pylint inspections.

# Testing
* Type `make test` to run unit tests. This involves executing code in the project to make sure it behaves as expected. Currently this is limited to testing certain low-level Python classes, but may be expanded over time to test things such as game scripts, powerups, UIs, etc. In general you shouldn't need to worry about this for now.

# Updating
* Type `make update` to update the project structure for any changes you have made. This includes updating asset lists, Makefiles, and other project files for the current state of the project tree. It is a good idea to do this any time you add, remove, or rename game scripts or other files so they are properly incorporated into subsequent builds. If you can't figure out why importing your shiny new Python module from within the game is failing, you probably forgot to do this.

# Preflighting
* Type `make preflight` to preflight the project. This essentially is the same as formatting, updating, and then running checks and tests. This is a good final step to perform before pushing commits, minimizing the likelihood that your commits will fail CI testing when they hit the GitHub server.

# Other Environments
Aside from the 'full' ballistica development environment described above, other limited development environments may be available depending on your platform. The following are examples (feel free to add to this is you have a workflow that works for you)
- [[Coding Environment (Android)]]