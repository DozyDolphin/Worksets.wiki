## The Menu

From the indicator menu you can activate your created worksets by clicking them. When a workset is activated, you can close it gracefully by clicking it again (you *should* be prompted to save your work) 

| ![Tray Menu](images/tray_menu.png) | | ![Tray Menu activated](images/tray_menu_activated.png) |
|:---:|:---:|:---:|
| Tray menu | | Tray menu with activated workset |

You can also access the manage worksets and settings menu, and finally you can choose to close the application.

## Managing worksets

In the managing worksets dialog you can create, edit and delete your worksets.
You can also rearrange the order worksets appear in the indicator menu by dragging and dropping them

| ![Manage Worksets](images/manage_worksets.png) |
|:---:|
| Dialog for managing worksets |

* Delete worksets by marking them and using the delete button

* Edit a workset by double clicking on it

You can create a new workset

### Creating (or editing) a workset

| ![Workset dialog](images/workset_dialog.png) |
|:---:|
| Dialog for creating/editing worksets |

#### Name
Each workset must have a unique name. A maximum length of XX characters for the name is recommended. 

#### Supplying an Init script
You can supply a bash script to be run initially when launching the workset.

To make sure it works please adhere to the following guidelines:

* Understand the code you specify for execution - it *will* be executed with **no regards for the safety of your system**.
* Please put the following shebang at the top of the file, which should guarantee execution on most linux systems:

```
#!bash

#!/usr/bin/env bash
```
* Make sure the file is executable
* Use absolute filepaths in your script
* Test your script *before* marking it for execution through Worksets

#### Managing apps

You can rearrange the launch order of apps in the workset by drag and drop. *The app that should have initial focus should be last on the list*.

You can delete apps by marking them and using the delete button.

#### Configuring an application

| ![App dialog](images/app_dialog.png) |
|:---:|
| Dialog for creating/editing applications |

##### Name
Give the app a name. Choose an appropriate name for what the app is used for - e.g. if you're launching Youtube in your browser call it Youtube and not Firefox/Chrome.

##### Executable
The executable (terminal command) to start the app - e.g. firefox, subl, gnome-terminal

##### Parameters
Say you want to open a specific website in a new window in firefox - e.g. --new-window https://google.com
Use the man page or search online for parameters available for the app in question.

##### Creates a new window
This has been specifically implemented for the firefox parameter --new-tab, but might prove useful in other circumstances.
If unchecked it prevents Worksets from searching for a new window, and of course prevents you from defining the placement of this non-existant window.

##### Positioning
The placement of your launched app is chosen by three parameters and configured with dropdown menus:

###### Placement
As of now Worksets has 13 predefined possible placements: Maximized, Top, Bottom,Upper left, Left, Lower left, 1/3 left, 2/3 left, Upper Right, Right, Lower right, 1/3 right and 2/3 right

###### Desktop 
The number of virtual desktops you have activated on your system.

###### Monitors
The number of monitors connected to your system, numbered from upper left corner to lower right corner.


(Available Desktops and Monitors are updated at the launch of Worksets, and can be rescanned from the settings menu.)

##### Has a splash screen
Check if the application shows a splash screen on startup. This will wait for the application window to 

##### Uses existing window if present
If the application detects if there are open windows on launch and uses them, use this option.

## Settings

| ![Settings dialog](images/settings_dialog.png) |
|:---:|
| The settings dialog |

* Rescan available monitors and desktops

* Change the language of Worksets. At the moment the only available languages are: English and Danish.

* Change the default directory for choosing scripts in the App dialog. Default directory is your home folder.

* Enable or disable logging for Worksets. 

* Change the loglevel. Default setting is **Warning**

* Change the location for log files from Worksets. Default location is ~/.config/worksets/logs.
