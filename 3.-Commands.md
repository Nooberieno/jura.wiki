# Commands
This page contains every command and their arguments that are available in jura

Below you can see how to type a command and an argument. Not every command has an argument so it may not be necessary.
```sh
jura command argument
```

## List of commands
This section contains all commands and their arguments

* editconfig
```sh
jura editconfig
```
Opens the configuration file and allows you to edit it
***
* makeconfig
```sh
jura makeconfig
```
If for some reason the config file is deleted or not created you can run the makeconfig command to create it

If this is the case you will get a `Made config file` message

The makeconfig command can also be used to check if the configuration file is made 

If the file is made you will get a `Config already exists` message
***
* setconfig <argument>
```sh
jura setconfig default
```
This command resets the configuration settings to the default configuration settings

```sh
jura setconfig <filename>
```
This command allows the user to set their own config file

Here are the steps to use this command properly when making your own configuration file
1. make a configuration file that follows the [configuration](https://github.com/Nooberieno/jura/wiki/Configuration) rules of jura
2. copy the location of that file
3. open the terminal and copy the command
4. replace \<filename> with the location of your configuration file
***