Open SVP

# Installation
In order to run Open SVP it requires two software :
* Python 2.7 
* Git

# Steps

From a command prompt, **Run** the command to install the latest libraries

1. `pip install -r svp_requirements.txt`

From a command prompt, **Run** the Open SVP script 

2. `python ui.py`

# Status
* NRCAN-CanmetENERGY is putting effort to update and convert existing libraries to Python 3+.
  * One file vs one directory options
  * External libraries possible
* Multiples updates limitation:
  * PySunspec is not yet at 3.7
  * Proprietary Equipment API’s not yet at 3.7 (HIL)
  * PyInstaller is having trouble creating one .EXE for 2.7
* Possible feature
  * Real time plotting (CanmetENERGY – On Hold)
  * Better time accuracy with multiprocessing (CanmetENERGY – On Hold)
  * Waveform analysis (– Starting slowly) 
  * Measurement Uncertainty 
    * Can be implemented through a library
    * Waveform capture (e.g. triggering method, synchronizing with other equipment, etc.)
