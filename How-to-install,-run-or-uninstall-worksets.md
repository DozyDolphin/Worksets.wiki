It is recommended to install via pip, since Worksets can then easily be uninstalled again.

## Install

**0.** Install dependencies

`(sudo) apt install wmctrl xdotool python3-pyqt5 python3-pip`

**1.** Download source distribution [here](https://github.com/DozyDolphin/Worksets/releases)

**2.** Navigate to the .tar.gz file and run:

`pip3 install --user worksets-X.X.tar.gz`

**(3.)** When you install from pip with the --user flag it can be necessary to add
`export PATH=~/.local/bin:$PATH` to your .bash_profile or .profile. read more [here](https://askubuntu.com/a/60221/372189)

## Run

**1.** Ctrl+Alt+T to open a terminal window.

**2.** If you added `~/.local/bin` to your path, type: `worksets`.
       Else type `~/.local/bin/worksets`

## Uninstall

**1.** Ctrl+Alt+T to open a terminal window.

**2.** Run:

`pip3 uninstall worksets`

**(3.)** If you have run the program, remove the folder:

`~/.config/worksets`

### Remove dependencies

`sudo apt remove wmctrl xdotool python3-pyqt5`

`sudo pip3 uninstall tinydb`