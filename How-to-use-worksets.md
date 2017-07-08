Worksets is an application for configuring groups of applications to be launched and placed at specified locations on your desktop. When you launch Worksets it puts an entry in the systemtray, from where you will access the application.  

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

## Creating (or editing) a workset

A workset consists of a number of applications and optionally an "init-script" that runs initially when the workset is executed. You can arrange the launch order of applications in the workset by drag and drop. *The application that should have initial focus should be last on the list*.

| ![Workset dialog](images/workset_dialog.png) |
|:---:|
| Dialog for creating/editing worksets |

* Each workset must have a unique name.
* Delete applications by marking them and using the delete button.
* Test your Workset when configured by using the test button.

### Supplying an Init script
You can supply a bash script to be run initially when launching the workset.

To make sure it works please adhere to the following guidelines:

* Understand the code you specify for execution - it *will* be executed with **no regards for the safety of your system**.
* Make sure the file is executable
* Use absolute filepaths in your script
* Test your script *before* marking it for execution through Worksets

## Adding an application
Here you specify which application to run (and parameters for the application if desired), and where the application window should be placed on your desktop. You also have the possibility to specify whether executing the application will create a new window (e.g. - launching firefox with the --new-tab parameter does *not* launch a new window), whether the application uses a splash screen and if it will use an existing window if the application is already running when executing.

| ![App dialog](images/app_dialog.png) |
|:---:|
| Dialog for creating/editing applications |

*By default "Creates a new window" is enabled, and "Has splash screen" and "Uses existing window if one is present" are disabled.*

#### Has a splash screen
Enable this if the application launches with a splash screen. Otherwise Worksets will not be able to find the correct window to place. 

#### Uses existing window if present
If the application detects if there are open windows on launch and uses them, use this option. Otherwise no window will be found, and the application can't be placed.

### Placement

The placement of your launched app is chosen by three parameters and configured with dropdown menus. At the launch of Worksets, the number of monitors and virtual desktops and their arrangement are determined.
*Monitors and desktop are numbered from upper left to lower right.*

As of now Worksets has 13 predefined possible options for placing the window: 
* Maximized 
* Top
* Bottom
* Upper left
* Left
* Lower left
* 1/3 left
* 2/3 left
* Upper Right
* Right
* Lower right
* 1/3 right
* 2/3 right


## Settings
From the settings dialog you can rescan your desktop configuration, change the language, choose a default script library and handle various logging options.

| ![Settings dialog](images/settings_dialog.png) |
|:---:|
| The settings dialog |

* Rescan available monitors and desktops  
  *As of now, no confirmation is shown to the user that the scan has happened and configuration possibly updated.*
* Default directory for scripts is your home folder.

### Language
Default is set to System locale - if your language isn't supported it defaults to english.  
*At the moment the only available languages are: English, danish.*

### Logging
* Enable or disable logging for Worksets - by default *enabled*. 
* Change the loglevel. Default level is *Warning*.
* Change the location for log files. Default location is *~/.config/worksets/logs*.