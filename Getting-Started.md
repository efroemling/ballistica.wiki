This repository contains not only sources for the game, but also an environment for automatically downloading and running game binaries, type-checking and formatting code, and other handy functionality.

# Preparing Your Environment
You will need an up-to-date Mac, Windows, or Linux machine to work with Ballistica. (though limited development may be possible in [other environments](#other-environments)). You will also need a basic understanding of a Unix command line. Per-platform details as follows:

### Mac
* You should be running the latest macOS, since that's what my test binaries get built on.
* Test binaries are built against libraries from [Homebrew](https://brew.sh), so you will need that too.
* To install necessary dependencies, run `brew install libogg libvorbis sdl2 python@3.7`
* You will need `python3.7` available in your PATH (try running `which python3.7`). At this time, homebrew's 'python' package makes only 3.8 visible by default, so you have a few options to get 3.7 visible too:
  * You can run `brew switch python 3.7` to make 3.7 the default for your system. (To me this seems dangerous though; I'd rather let homebrew do its default thing)
  * You can make symlinks for 3.7: `cd /usr/local/bin && ln -s /usr/local/opt/python@3.7/bin/python3.7* .`
  * You can add `/usr/local/opt/python@3.7/bin` to your PATH which has a similar effect (though make sure to add it at the end so commands like `python3` still resolve to the newer version)

### Linux
* Linux test binaries are built on Ubuntu 18.04 for x86-64, so you will need that or something newer. My general plan is to always build the game on the latest Ubuntu LTS release and the newest version of Python available on that release (I will update for 20.04 once its .1 release is out).
* To install necessary dependencies, run `sudo apt update && sudo apt dist-upgrade && sudo apt install python3.7 python3.7-dev python3-pip python3-setuptools libopenal-dev libsdl2-dev libvorbis-dev cmake`
* You may have to fix one bit of breakage: try launching `python3.7` and typing an invalid command such as `foo`. If you see a long traceback containing "ModuleNotFoundError: No module named 'apt_pkg'", your environment needs to be fixed. Try the following to fix it: `cd /usr/lib/python3/dist-packages && sudo ln -s apt_pkg.cpython-36m-x86_64-linux-gnu.so apt_pkg.so`. More info about this problem/workaround can be found [here](https://stackoverflow.com/questions/13708180/python-dev-installation-error-importerror-no-module-named-apt-pkg).

### Windows
* The workflow in Windows involves the same Unix tools as on Mac & Linux, but run through [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about) which is available in Windows 10. Follow the instructions to install WSL, and then install the Ubuntu 18.04 LTS distro. You should now be able to bring up a Linux terminal from Windows and run Unix commands such as `ls`.
* Note that as of Windows 10 build 2004 (released spring 2020) WSL version 2 is available which runs MUCH faster for our purposes. Follow your instructions [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to upgrade your setup if you'd like (though everything should still work under WSL 1).
* To install necessary dependencies, run `sudo apt update && sudo apt dist-upgrade && sudo apt install python3.7 python3-pip python3-setuptools make`
* Check step 3 in the Linux list above (look for missing 'apt_pkg'). The same problem/solution may apply here.


### Wrapping Up
* At this point, no matter the platform, you should have a working Unix terminal, and typing `which python3.7` should show you the path to a working Python binary.
* Clone the Ballistica repo: `git clone https://github.com/efroemling/ballistica.git` (or with ssh: `git clone git@github.com:efroemling/ballistica.git`)
* Now `cd ballistica` to jump into the project root. Tools and commands should always be run from the project root unless they state otherwise.
* Lastly, you'll need to install a few Python modules used by the game and tools. To list them, run `tools/pcommand list_pip_reqs`. To install them, run `tools/pcommand install_pip_reqs`
* You should now be ready to go 👍.

# Basics
* Most high level functionality is contained in the Makefile at the project root. Run `make help` or simply `make` to print a list of available targets that can be run along with short descriptions for them.

# Running
* To run the game, type `make prefab-debug`. This should download any required asset files and prebuilt binaries for the current platform and then build and launch the game.
* You can edit game scripts under assets/src/ba_data/python and then run the same command again to see your changes.
* You can use targets such as 'prefab-debug-build' to build the game without running it.
* To build for a platform other than the one you are running on, you can use targets such as 'prefab-windows-debug-build'. Run `make help` or look at the Makefile to see all the options under the 'Prefab' section.
* Debug builds contain extra code to check for errors, so it is a good idea to use them while editing scripts. They run significantly slower than release builds, however. To run an optimized, full-speed version of the game, do: `make prefab-release`.

# Formatting
* Type `make format` to run auto-formatting on all code in the project. This can take a while the first time but should be much faster on subsequent runs (it only visits files that have changed since the last run).

# Checking
* Type `make check` to run all type-checks and lint-checks on your code. This may take a while the first time you run it but should be faster on subsequent runs. You can also run checks individually via commands such as `make mypy` or `make pylint` (run `make help` and look at the "Checking" section to see what is available)
* All Python code in Ballistica is set up to use [Mypy](http://mypy-lang.org), which adds type-checking to Python code. Type checking is completely optional and you are free to ignore it for your own mods, but any code submitted to the Ballistica project must be type checked. I have found it makes the codebase much more maintainable and less fragile overall. Mypy tends to run very fast, so running `make mypy` often while working can be handy.
* All Python code in Ballistica is also set to use [Pylint](https://www.pylint.org), which helps enforce good coding standards and provides some additional type safety via its own introspection. Like Mypy, this is completely optional for your own mods but any code being submitted upstream to Ballistica must pass Pylint inspections.

# Testing
* Type `make test` to run unit tests. This involves executing code in the project to make sure it behaves as expected. Currently this is limited to testing certain low-level Python classes, but may be expanded over time to test things such as game scripts, powerups, UIs, etc. In general you shouldn't need to worry about this for now.

# Updating
* Type `make update` to update the project structure for any changes you have made. This includes updating asset lists, Makefiles, and other project files for the current state of the project tree. It is a good idea to do this any time you add, remove, or rename game scripts or other assets so they are properly included in subsequent builds. If you can't figure out why importing your shiny new Python module from within the game is failing, you probably forgot to do this.

# Preflighting
* Type `make preflight` to preflight the project. This essentially is the same as formatting, updating, and then running checks and tests. This is a good final step to perform before pushing commits, minimizing the likelihood that your commits will fail CI testing when they hit the GitHub server.

# Other Environments
While the 'full' ballistica development environment is only officially supported on the above platforms, some types of development are still possible on other platforms. The following are examples (feel free to add to this is you have a workflow that works for you)
- [[Coding Environment for Android]]