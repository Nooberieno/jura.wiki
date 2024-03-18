# This page contains the history of all the versions of jura in chronological order  

# Version 1
## 1.0
version 1.0 was the start for jura and introduced its core functionality as a terminal text editor  
it used Ctrl + S to save the file and Ctrl + Q to quit the program

## 1.1
added very basic searching.  
you needed to type in the text you wanted to find and press enter.  
it would then put the cursor at the beginning of the text you where searching for

## 1.2
1.2 expanded the search feature to support incremental search
this means the cursor updates when a new match is found

## 1.3
when pressing ESC after searching with Ctrl-F the cursor position is restored to where it was before pressing Ctrl-F

## 1.4
ability to go to next or previous match with the arrow keys when searching with the Ctrl-F keybind

# Version 2
## 2.0
highlights digits in any file

## 2.1
highlights search results when searching with Ctrl-F

## 2.2
changed digit highlighting to support decimals which use a '.'

changed digit highlighting to not highlight digits that are followed by a letter, for example int32 is not highlighted but 32int is

## 2.3
file detection for files that end with the .c .h or .cpp file extension

digit highlighting is now only enabled for these files

these files also have highlighting for both double and single quoted strings

## 2.4
jura now fully supports syntax highlighting in following programming languages:

C,
C++,
Python,
Lua,
Rust,
Javascript,
Typescript,
C#,
Java,
GO,
Swift,

jura now also detects and partially highlights certain other filetypes, these include:

JSON,
HTML,
CSS,

Any files that do not have syntax highlighting are not detected and will display "no filetype detected"

## 2.5
jura now also fully supports base TeX and base LaTeX

for jura to detect TeX files they need to have the .tex extension

for jura to detect LaTeX files they need to have the .ltx extension

## 2.6
jura now has syntax highlighting for the PHP, Ruby and Kotlin programming languages

# Version 3
## 3.0
jura now stores the syntax highlighting colors and first line character in a config.jura file which is located in the home folder

## 3.1
added an editconfig command.

type jura or ./jura (depending on your installation) followed by "editconfig" to adjust your config file

## 3.2
added an setconfig command. 

type jura or ./jura (depending on your installation) followed by "setconfig" "path/to/your/config"

## 3.3
added a default argument to the setconfig command and a makeconfig command

type ./jura setconfig default to restore the default options

if for some reason the config.jura file gets deleted, you can restore it with the default configuration by openening jura or running the makeconfig command

type ./jura makeconfig to ensure the config exists, if not it will be created

**Bug fixes**

fixed a bug that did not allow for a custom config to be set if it was outside of the folder where the binary was made

fixed the bug that did not restore the terminal emulator properly

## 3.4
fixed a bug that caused the empty line character from the config to not actually be displayed

removed some old code that reused certain libraries and declared unused variable

added documentation to make the code more accesable

## 3.5
this release introduces the official jura wiki found at https://github.com/Nooberieno/jura/wiki  
and added more support for the community on the github repository

**Bug fixes**
fixed the bug that did not resize the editor in jura when the terminal changes, but it does require a keypress to update
fixed a visual bug that made the terminal layout look weird when using print statements in the code

# version 4
## 4.0
this release adds the feature to go to a specific line with the Ctrl + G keybind