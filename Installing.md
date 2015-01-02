It would be possible to create installers (e.g. a Windows setup.exe
or a Linux package).  While this would make the application much easier to use,
I do not have time to do this.

In the meantime, I have included some instructions below for manually installing the jar file.
Unfortunately, I am not sure how to do this on many operating systems.
Feel free to contribute instructions to this page.

In all cases you will need Java SE Runtime 6 or later installed.

PLEASE FOLLOW THESE INSTRUCTIONS AT YOUR OWN RISK.  In some cases you need
to make changes as an administrator.  Your particular circumstances may
require modifications to these instructions.  I assume you are familiar enough
with the commands to use them safely.

# Windows
I have performed the following instructions on a Windows 8 PC.  While I have
not tried them on any other versions of Windows, I assume the commands will work on 
Windows XP and later.

After performing the install, you will be able to double click on .desktop and
.webloc files to launch them.  Note that when you double click a file, a
Command Prompt window will briefly appear.  I chose to leave this as-is.

1) Copy LaunchWebShortcut.jar to a location of your choice.  I put it in "C:\Utilities".

2) Open a Command Prompt as an administrator.

3) Create file associations for the shortcut files (the ones not supported
   by windows).  I gave the associations the same names as the extensions:

    assoc .desktop=desktop
    assoc .webloc=webloc

4) Create the file type command associations:

    ftype desktop=java -jar C:\Utilities\LaunchWebShortcut.jar "%1"
    ftype webloc=java -jar C:\Utilities\LaunchWebShortcut.jar "%1"

# Linux
There are so many Linux distributions and file managers that I will not
attempt to write general instructions.  I have included instructions
for Ubuntu below, although these instructions will probably vary depending on
the version you are using.

## Ubuntu 12.04
This is how I set the application up on Ubuntu 12.04.  This allows you
to open a shortcut by right clicking on it and then selecting
Scripts | Launch Shortcut.  Unfortunately, this requires multiple clicks.
Trying to make it work by using a double click instead seemed complicated.
There does not appear to be a consistent way to create file associations
without having to open and edit files, or by using programs such as ubuntu-tweak.
Additionally, to make a file association it appears that you need a mime type
associated with the file, which creates additional complexity.

1) Copy the jar file to a location of your choice.  I put it in "/usr/local/bin":

    sudo cp LaunchWebShortcut.jar /usr/local/bin

2) Create a folder to place the launcher script (note it may already exist):

    mkdir -p ~/.gnome2/nautilus-scripts

3) Create a script in "~/.gnome2/nautilus-scripts" named "Launch Shortcut"
   with the following contents:

    #!/bin/bash
    java -jar /usr/local/bin/LaunchWebShortcut.jar "$*"

4) Make the script executable:

    cd ~/.gnome2/nautilus-scripts
    chmod +x "Launch Shortcut"

# Apple/Mac/OSX
I am not sure how to install on Apple PCs.  I do not have one, nor
do I have one to experiment with.

# Solaris
Solaris is not currently supported.