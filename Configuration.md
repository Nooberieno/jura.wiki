# This page is currently incomplete and is being worked on

# Configuration
this page contains all information on how the configuration of jura works and how to make your own configuration file for jura  
this page does not contain the commands required to set your configuration file, this information can be found on the [commands page](https://github.com/Nooberieno/jura/wiki/Commands)

# config.jura
the configuration file that jura uses is the config.jura file located in the home folder
if you do not see this file you can run the makeconfig command
```sh
jura makeconfig
```
the inside of the config.jura file looks like this  
![Screenshot from 2024-03-09 18-30-03](https://github.com/Nooberieno/jura/assets/124163902/d8799d4c-7986-4be5-bca5-13805a878833)

the config file contains 7 numbers which dictate the colors that are used with syntax highlighting  
the config file also contains 1 character  
this character is the character that is displayed on the empty lines in the jura editor  
now some of you might be confused as to how jura gets its colors from a 2 digit number
jura currently uses ANSI colors codes for the C programming language, which jura implements in such a way that they are a 2 digit number

## how does jura use its config
this section contains a list what all of the numbers and charaters in the config file mean to jura, starting with the numbers
1. 

## jura's configuration rules
1. not all of the config sections must have a value
2. if not all of the config sections have a value there cannot be an empty line character
3. all of the numbers must be a valid ANSI color code
4. the config must be otherwise empty