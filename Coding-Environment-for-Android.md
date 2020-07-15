# Overview
This page will help you to set up Coding Environment on Android. You can create, compile, debug, and format your mods in this environment. 

Note: This isn't the info of how to 'make prefab' for Android. 

# Requirements

* You need to have little knowledge of how to **change directory** using _cd_.
* Your Device must have **_400+ mb of space._**
* Have BombSquad installed on your Device.
* You have to install:
  1. My App Sharer (By Jones Chi), 
  2. Pydroid 3, 
  3. Pydroid Repository Plugin, 

  from Play Store.**(NOT SPONSORED)**
* You have to install _ES File Explorer File Manager **v4.1.9.5.2**_ from Google or anywhere else.

# Caution
After installing ES File Explorer, **Restrict the app's Data and Wifi Usage** and **disable Auto-Update** in its Settings. _Since it was removed from Play Store because of **[Data Theft](https://www.androidpolice.com/2019/01/18/es-file-explorer-vulnerability-leaves-your-files-exposed-to-anyone-on-the-same-network/?amp)** and **[Fraud](https://en.m.wikipedia.org/wiki/ES_File_Explorer)**._

# Setup Steps
### Step 1
* Open My App Sharer.
* Click on BombSquad, Share, Export to SD.
* Now choose the location where you want to save the apk. (Let us suppose assume location _Downloads_)

Here we **saved the BombSquad apk**. 

### Step 2
* Open Es File Explorer.
* Go to Downloads, Long Click on BombSquad apk, A list of options will appear on bottom screen, Click on More, Open as, Other, Es Zip Viewer,  This time only.
* Now Click on assets, ballistica_files, ba_data, Long click on python and with it select python-site-packages and data. 
* Tap on Extract and then on Ok. 

Here we now have **extracted the inner files/scripts of BombSquad** which we need. 

### Step 3
* Now a new folder will be there in the Downloads with name **net.froemling.bombsquad**. 
* Rename the folder to whichever name you want (Let us suppose the name _Froemling_). 
* Open Froemling, click on assets, ballistica_files, ba_data, python-site-packages.
* Move all the contents of folder to folder python and delete folder _python-site-packages_. Now move python and data folder to Downloads/Froemling.
* Now delete _assets_ folder.

Here we have **simplified the directory structure**. 

### Step 4
* Now open the [Ballistica Repo](https://github.com/efroemling/ballistica) on Google Chrome.
* Click on assets, src, ba_data/python, _ba.py.
* Click on Raw Button, Now click on 3 vertical dots in the up left corner and then click on download webpage button.
* Now _ba.py will be downloaded in the Downloads Folder.
* Open Downloads folder in File Explorer and copy _ba.py to the python folder which is there in Froemling Folder.

Here we have downloaded _ba.py, which is a dummy module. **The actual real _ba.py** _exists inside the game_. **Without having the dummy _ba.py in our python folder**, our _IDEs would not work and give errors_. Nutshell: It helps our IDEs to work properly while compiling scripts. 

### Step 5
* Open Pydroid 3, Click on 3 horizontal dots in the top left corner, Click on Terminal.A screen will appear.
* Type ```pip install pylib``` and press done. Now wait till pylib is installed. After that type ```pip install autopep8```.
* After both are installed you can exit Pydroid 3.

Here we have **downloaded all the necessary packages** to work with compiling of scripts. 

Now your Setup is Ready for Coding.

# Coding IDE
You can open and edit .py files on both Es File Explorer(Editor) and Pydroid 3(IDE)

I(Benefit-Zebra) usually prefers to use Es File Explorer. But then, its your choice.

# Compilation and Debugging

Once you have written your code, move your file to Downloads/Froemling/python. Open your file in Pydroid 3 and click on Run/Play Button.

If there are no errors, it will show [program finished].

It will only show Syntax errors. User Error and Runtime Error has to be handled by you as usual.

# Formatting code

Follow the [Coding Style Guide](https://github.com/efroemling/ballistica/wiki/Coding-Style-Guide).

To automatically format your code to PEP8, open Terminal in Pydroid 3. Use cd to go to the folder where script is there(Downloads/Froemling/python).

After this, type ```autopep8 --in-place --aggressive --aggressive <filename>```

# Doubts 
For any doubts, Contact [me](https://github.com/Benefit-Zebra)(Benefit-Zebra).