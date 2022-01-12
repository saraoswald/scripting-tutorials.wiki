# Installing Scripts 

If you have a completed script that you would like to run, this guide will show you how to install it and make it easy to access with keyboard shortcuts. 

## Locate the Scripts Folder
1) To locate your Scripts folder, open InDesign. Open the Scripts panel (Window > Utilities > Scripts). Right-click on the **User** folder, and select `Reveal in Finder`. This is where you can save any JavaScript/ExtendScript files you want to run in InDesign.

<img width=400 src="https://github.com/saraoswald/Manga-Scripts/raw/master/resources/script-guide-2.png">

2) Save the JavaScript file in the folder you found in Step 1. When you open the Scripts panel in InDesign, you should now see the file.
4) You can run the file either by:
    - Right-click and select `Run Script`
    - Double-clicking on the script name
    - Assigning the script to a keyboard shortcut (see [Setting up Keyboard Shortcuts](#setting-up-keyboard-shortcuts) below)

## Setting up Keyboard Shortcuts
Once you have a file available in the Scripts panel, you can assign it to any available keyboard shortcut for easy access. 
1) In InDesign, open **Edit > Keyboard Shortcuts...**
2) Select the **Product Area** as **Scripts**
3) Select whichever script you'd like to assign a shortcut. In the **New Shortcut** field, press your desired keystroke, and then click **Assign** to save it. Finally, click **OK**. 

<img width=600 src="https://github.com/saraoswald/Manga-Scripts/raw/master/resources/script-guide-3.png">

*** 

# Debugging Scripts

## Setup
1) Install [Visual Studio Code](https://code.visualstudio.com/)
2) In VS Code, install the [Adobe Script Runner Extension](https://marketplace.visualstudio.com/items?itemName=renderTom.adobe-script-runner#installation)
3) Open Keyboard Shortcuts (On Windows, `File > Preferences > Keyboard Shortcuts` / On Mac, `Code > Preferences > Keyboard Shortcuts`)
4) In the search bar, type "adobescriptrunner"
![Keyboard Shortcuts window in VS Code](resources/vscode-keyboard-shortcuts.png) 
5) Reset the keybinding for `Command/Control + R` to be InDesign. [Refer to this guide for help with binding keyboard shortcuts.](https://code.visualstudio.com/docs/getstarted/keybindings#_keyboard-shortcuts-editor)

## Run a Sample Script
1) Make sure that InDesign is open.
2) In VS Code, open a new text file (`Command/Control + N`), and copy and paste the script below into it:
> alert("Hello World")
3) Press `Command/Control + R` (the shortcut from the setup section above), and you should get this popup in InDesign: 

![Keyboard Shortcuts window in VS Code](https://github.com/saraoswald/Manga-Scripts/raw/master/resources/vscode-keyboard-shortcuts.png) 


## ExtendScript Debugger Extension

The best option available for debugging scripts in Adobe CC at the time of writing is the [ExtendScript Debugger extension](https://marketplace.visualstudio.com/items?itemName=Adobe.extendscript-debug) for VS Code.  

(to be continued)