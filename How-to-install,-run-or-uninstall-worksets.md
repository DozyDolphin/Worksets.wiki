It is recommended to install via pip, since Worksets can then easily be uninstalled again.

## Install

**0. Install dependencies**

`(sudo) apt install wmctrl xdotool python3-pyqt5 python3-pip`

**1. Download source distribution here**

**2. Navigate to the .tar.gz file and run:**

`pip3 install --user worksets-X.X.tar.gz`

# Run

**1.** Ctrl+Alt+T to open a terminal window.

**2.** type

`worksets`

#Uninstall

## Uninstall with pip

**1.** Ctrl+Alt+T to open a terminal window.

**2.** Run:

`pip3 uninstall worksets`

**(3.)** If you have run the program, remove the folder:

`~/.config/worksets`

### Remove dependencies

`sudo apt remove wmctrl xdotool python3-pyqt5`

`sudo pip3 uninstall tinydb`