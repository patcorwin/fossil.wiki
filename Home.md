Welcome to the fossil wiki!

Fossil aims to be an easy to use rigging an animation toolset.

## Installation

* Download, unzip and put the "motiga" folder in one of your Maya script folders (see below if you need help finding a directory).

* Get Qt.py from here https://github.com/mottosso/Qt.py/blob/master/Qt.py Place it in a scripts folder (adjacent to the motiga folder is fine). This beautiful file makes supporting Maya's change to PySide2 in 2017 painless.

### Finding A Valid Python Scripts Directory

Open Maya, the script editor and run the following code in a Python tab:

    import sys
    print '\n'.join(sys.path)

This will print out all the places you can place scripts.  Many of them contain core library files and are probably a bad idea to add to (because you'll forget where it is) but one should be in your Documents folder if you are on Windows.

### Usage
To open the GUI to create a rig, open the script editor and, in a Python tab, run:

    import motiga.tool.fossil.main
    motiga.tool.fossil.main.RigTool()


### IK/FK and Space switching Right Click Menu

Find, or create `userSetup.py`.  To find it, open Maya, the script editor, and enter the following code in a Python tab:

    import userSetup
    print userSetup.py

If you get an error ending with `# ImportError: No module named userSetup # ` you need to make a text file.  If you are on Windows, this can be tricky because, depending on your settings, you'll create `usersetup.py.txt` and it won't work.  If that happens, you can use the command line to create a file
1. Hold `shift` as you right click an empty part of the folder
2. Select `Open Command Window here`
3. Enter `echo.>userSetup.py`

Now you can edit it and add the following lines:

    from pymel.core import mel
    mel.evalDeferred('python "import motiga.tool.animDagMenu"')

Restart Maya, open a rig, and right click a rig controller.  You should now see options for ik/fk and spaces if applicable.

## Tutorials

[Creating a Basic Biped](Creating-a-Basic-Biped)

## How To's

## Reference

## Etc