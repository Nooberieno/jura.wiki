# This page is currently being worked on and is not up to date

# Installation Guide Non-Arch Linux
Clone the repository and open the folder in the terminal.

Install GNU Make and the gcc compiler.

Run the 'make' command in the terminal.

If this does not work you can run the command manually.

Type cc jura.c -o jura -Wall -Wextra -pedantic -std=c99 in to the terminal.

You should now be able to replicate the usage.

***

# Installation Guide Arch Linux
jura is availlable on the AUR as jura

You can also follow the regular installation guide

***

# Extra Setup
If you want to have acces to jura from anywhere you need to add it path to your .bashrc file.

Locate your .bashrc file(usually located in your home folder).

add this to your .bashrc file export PATH="$PATH:path/to/jura".

replace path/to/jura with the path to the jura binary you created in the installation guide.

you should now be able to run jura anywhere instead of ./jura in the folder of the binary.