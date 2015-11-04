Welcome to the The-Editor wiki!

Another way to open a file in Atom is from the command line using the atom command. If you’re on a Mac, the Atom menu bar has a command named “Install Shell Commands” which installs the atom and apm commands if Atom wasn’t able to install them itself. On Windows and Linux, the atom and apm commands are installed automatically as a part of Atom’s installation process.

You can run the atom command with one or more file paths to open up those files in Atom.

    $ atom -h
    Atom Editor v0.152.0

    Usage: atom [options] [path ...]

    One or more paths to files or folders may be specified. If there is an
    existing Atom window that contains all of the given folders, the paths
    will be opened in that window. Otherwise, they will be opened in a new
    window.

    ...
This is a great tool if you’re used to the terminal or you work from the terminal a lot. Just fire off atom [files] and you’re ready to start editing.

#Command Palette

In that welcome screen, we are introduced to probably the most important command in Atom, the “Command Palette”. If you hit cmd-shift-P while focused in an editor pane, the command palette will pop up.

##Note

Throughout the book we will use shortcut keybindings like cmd-shift-P to demonstrate how to run a command. These are the default keybindings for Atom on Mac. They may occasionally be slightly different depending on your platform.

You can use the Command Palette to look up the correct keybindings if it doesn’t work for some reason.

This search-driven menu can do just about any major task that is possible in Atom. Instead of clicking around all the application menus to look for something, you can just hit cmd-shift-P and search for the command.


#Developing Node Modules
Atom contains a number of packages that are Node modules instead of Atom packages. If you want to make changes to the Node modules, for instance atom-keymap, you have to link them into the development environment differently than you would a normal Atom package.

##Linking a Node Module Into Your Atom Dev Environment

Here are the steps to run a local version of a node module not an apm within Atom. We’re using atom-keymap as an example:

    $ git clone https://github.com/atom/atom-keymap.git
    $ cd atom-keymap
    $ npm install
    $ npm link
    $ apm rebuild # This is the special step, it makes the npm work with Atom's version of Node
    $ cd WHERE-YOU-CLONED-ATOM
    $ npm link atom-keymap
    $ atom # Should work!

After this, you’ll have to npm install and apm rebuild when you make a change to the node module’s code.