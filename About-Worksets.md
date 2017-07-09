Worksets helps you to quickly launch and arrange multiple applications in your desktop environment to support a specific workflow.

It runs on python 3/PyQt 5, relies on TinyDB, wmctrl and XDOTool. 
Built for Unity 7 (R.I.P) and has been tested on Ubuntu 16.04.

### Features

* Create worksets for running and placing apps in predefined positions on the monitor and desktop of your choice
* Define scripts to be run at start of workset launch
* Easy access to use, create and manage your worksets through the systemtray
* Open *and* close worksets from the systemtray (you *should* be prompted to save your work)

### Requirements
* Unity 7 with X11 window manager (Tested on Ubuntu 16.04)
* Python 3
* PyQt5
* TinyDB
* wmctrl
* xdotool

## Why?
Some workflows involves multiple "applications" and regularly switching between them.
Such a workflow could be something you do every day or something you need to work on for a limited time. 

Some people who have multiple monitors, use multiple desktops or just have a lot of screen estate, likes to arrange their windows the same way each time so they "know where they are". This means trivial setup at the beginning of the work session.

With Worksets you can make this setup once and rely on the click of a button to set it up for you afterwards. This could all be done with bash, wmctrl and xdotool already, but you would have to fiddle around with x and y coordinates and sizes, full desktop area etc. which could be a cumbersome proces (especially if the hardware setup later changes) and as such would quickly eat up the benefits timewise of doing this.

## How?

As such Worksets is mostly a wrapper for wmctrl (and xdotool due to Unitys quirks).

## So..?

You will still have to configure the worksets manually, but the configuration has been made a gazillion times easier than doing it with wmctrl and xdotool.

What you need to do is:

* Specify the executable you want to launch
* Supply specific parameters for the executable (say if you want to open a website or a specific file)
* Choose between predefined placements on available monitors and desktops
* save and repeat until your workset is complete 

The available desktops and monitors are determined at launch of the application, and you can do a rescan through the settings menu.