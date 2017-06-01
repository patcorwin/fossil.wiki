Welcome to the fossil wiki!

Fossil aims to be an easy to use rigging an animation toolset.

## Installation

* Download, unzip and put the "motiga" folder in one of your Maya script folders.

* Get Qt.py from here https://github.com/mottosso/Qt.py/blob/master/Qt.py Place it in a scripts folder (adjacent to the motiga folder is fine). This beautiful file makes supporting Maya's change to PySide2 in 2017 painless.

### IK/FK and Space switching Right Click Menu

Find, or create `userSetup.py` and add the following lines:

    from pymel.core import mel
    mel.evalDeferred('python "import motiga.tool.animDagMenu"')

## Tutorials

[Creating a Basic Biped](Creating-a-Basic-Biped)

## How To's

## Reference

## Etc