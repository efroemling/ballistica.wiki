This repository contains not only sources for the game, but also an environment for automatically downloading and running game binaries, type-checking and formatting code, and other handy functionality.

# Prepping Your Environment
You will need an up-to-date Mac, PC, or Linux machine to work with Ballistica. You will also need a basic understanding of the Unix command line. Per-platform details as follows:

### Mac
* You should be running the latest macOS, since that's what my test binaries get built on.
* Test binaries are built against libraries from [Homebrew](https://brew.sh), so you will probably need that too.
* To get necessary dependencies, run `brew install libogg libvorbis sdl2`
* You will also need to have Python 3.7 available. Run `which python3.7` to see if you have it. Homebrew's 'python' formula will likely give you a newer version so you may need to explicitly download an older installer from [python.org](https://www.python.org) or use something like [pyenv](https://github.com/pyenv/pyenv).

### Linux
* Linux test binaries are built on Ubuntu 19.04 for x86-64, so you will need that or something similar. In the future I plan to always use the latest Ubuntu LTS release, starting once 20.04 LTS is released.
* You will need to have Python 3.7 available. Run `which python3.7` to see if you have it. This should be the default version on the Ubuntu distro mentioned above. If you don't have it or have a different version, you can use something like [deadsnakes](https://github.com/deadsnakes) or [pyenv](https://github.com/pyenv/pyenv) to get it.
* To get other necessary dependencies, try `sudo apt install python3-dev libopenal-dev libsdl2-dev libvorbis-dev cmake`

### Windows
* The workflow in Windows involves the same Unix tools as on Mac & Linux, but run through [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about). Follow the instructions to install WSL, and then install the Ubuntu 18.04 LTS distro. You should now be able to bring up a Linux terminal from Windows and run Unix commands such as `ls`.
* You will need Python 3.7, but Ubuntu 18.04 only includes 3.6. You can install 3.7 by running the following in your Linux terminal: `sudo apt-add-repository ppa:deadsnakes/ppa && sudo apt install python3.7 python3.7-dev python3-pip python3-setuptools`
* All dependencies for the pre-built Windows binaries are bundled with the binaries themselves, so there is no need to install SDL, Vorbis, or OpenAL libraries like there is on Mac/Linux.

### Wrapping Up
* At this point, no matter the platform, you should have a working Unix terminal from which you can run `which python3.7` and see a valid path.
* You'll need to install a few Python modules used by the game and tools: `python3.7 -m pip install pylint mypy typing-extensions pytz yapf`
* Clone the Ballistica repo: `git clone https://github.com/efroemling/ballistica.git`
* Now `cd ballistica` to jump into the project root. Tools and commands should always be run from the project root unless they state otherwise.
* You should now be ready to go 👍.

# Basics
* Most high level functionality is contained in the Makefile at the top of the project. Run `make help` to print a list of available targets that can be run along with short descriptions for them.

# Running
* To run the game, do `make prefab-debug`. This should download any required asset files and prebuilt binaries for the current platform and then launch the game.
* You can edit game scripts under assets/src/data/scripts and then run the same command again to see your changes.
* You can use targets such as 'prefab-debug-build' to build the game without running it.
* To build for a platform other than the one you are running on, you can use targets such as 'prefab-windows-debug-build'. Run `make help` or look at the Makefile to see all the options under the 'Prefab' section.
* Debug builds contain extra code to check for errors, so it is a good idea to use them while editing scripts. They run significantly slower than release builds, however. To run the game as fast as possible, do: `make prefab-release`.

# Formatting
* Run `make format` to run auto-formatting on all code in the project. This can take a while the first time you run it but should be much faster on subsequent runs (only visiting files that have changed since the last run).

# Checking
* Do `make check` to run all type-checks and lint-checks on your code. This may take a while the first time you run it but should be faster on subsequent runs. You can also run checks individually via commands such as `make mypy` or `make pylint` (run `make help` and look at the Formatting / Checking section to see what is available)
* All Python code in Ballistica is set up to use [Mypy](http://mypy-lang.org), which adds type-checking to Python code. Type checking is completely optional and you are free to ignore it for your own mods, but any code submitted to the Ballistica project must be type checked. I have found it makes the codebase much more maintainable overall.
* All Python code in Ballistica is also set to use [Pylint](https://www.pylint.org), which helps enforce good coding standards and provides some additional type safety via its own introspection. Like Mypy, this is completely optional for your own mods but any code being submitted upstream to Ballistica must pass Pylint inspections.

# Updating
* Do `make update` to update the project structure for any changes you have made. This includes updating asset lists, Makefiles, and other project files for the current state of the project tree. It is a good idea to do this any time you add, remove, or rename game scripts or other assets so they are properly included in subsequent builds. If you can't figure out why importing your shiny new Python module from within the game is failing, you probably forgot to do this.

# Preflighting
* Run `make preflight` to preflight the project. This essentially is the same as formatting, updating, and then checking. This is a good final step to perform before pushing commits, minimizing the likelihood that you will trip a CI check on the GitHub server.