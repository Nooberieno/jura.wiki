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
***
## how does jura use its config
this section contains a list what all of the numbers and charaters in the config file mean to jura, starting with the numbers
1. this number represents the color for all normal text (currently does not work due to a bug)
2. this is the color for the comments of programming languages
3. the color for the keywords used in the syntax for certain filetypes
4. this color is used for the types in programming languages
5. the color of strings in programming languages
6. this number is the color used for digits in certain filetypes
7. this is the color used to highlight matches when searching with Ctrl + F
the character is displayed on all empty lines in jura
***
## jura's configuration rules
1. not all of the config sections must have a value
2. if not all of the config sections have a value there cannot be an empty line character
3. all of the numbers must be a valid ANSI color code
4. the config must be otherwise empty
***
## making your own config file
jura allows you to make and set your own config files and swap between them  
this section gives details the steps for making and setting your own config file
1. make a file that follows the jura configuration rules
2. use the jura setconfig command to set your configuration file
```sh
jura setconfig <filename>
```
3. open jura and see your changes  
**note updating the file does not update the values that jura uses, you need to set the file as your config again**
***
# ANSI color code cheatsheet
this section is a cheatsheet for the ANSI color codes for the C programming language that are possible in jura
> technically there are other ANSI codes possible, but they dont behave as expected so they are not recommend for use
## regular colors

 Value    | Color  |
| -------- | ------ |
| 30m | Black  |
| 31m | Red    |
| 32m | Green  |
| 33m | Yellow |
| 34m | Blue   |
| 35m | Purple |
| 36m | Cyan   |
| 37m | White  |

## high intensity
| Value    | Color  |
| -------- | ------ |
| 90m | Black  |
| 91m | Red    |
| 92m | Green  |
| 93m | Yellow |
| 94m | Blue   |
| 95m | Purple |
| 96m | Cyan   |
| 97m | White  |