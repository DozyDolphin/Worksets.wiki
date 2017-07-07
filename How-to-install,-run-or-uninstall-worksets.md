It is recommended to install via pip, since Worksets depends on TinyDb (which can be fetched automatically).
Worksets can then also easily be uninstalled.

# Install

**0. Install dependencies**

`(sudo) apt install wmctrl xdotool python3-pyqt5`

if you want to install via pip:

`sudo apt install python3-pip`

**1. Download source distribution here**

### Installation via pip

**2. Navigate to the .tar.gz file and run:**

`sudo pip3 install worksets-X.X.tar.gz`

### Manual installation

**2. Navigate to the .tar.gz file and unpack it:**

`tar -xvzf worksets-X.X.tar.gz`

**3. navigate into the unpacked project folder and run:**

`python3 setup.py install`

# Run

**1.** Ctrl+Alt+T to open a terminal window.

**2.** type

`worksets`

#Uninstall

## Uninstall with pip

**1.** Run:

`pip3 uninstall worksets`

**2.** If you have run the program, remove the folder:

`~/.config/worksets`

## Manual uninstall

**1.** remove the folder worksets from

`/usr/local/lib/pythonVERSION/dist-packages/`

**2.** remove the bin from

`?`

**3.** If you have run the program, remove the folder:

`~/.config/worksets`

## Remove dependencies

`sudo apt remove wmctrl xdotool python3-pyqt5`


`sudo pip3 uninstall tinydb`