# Official versions of jura
currently the only official version of jura is the [AUR version](https://aur.archlinux.org/packages/jura)  
this guide also contains the installation guide for the [source/github version](https://github.com/Nooberieno/jura/releases/latest) but it is recommended to download jura via the AUR if your system allows it. 

# Installation guide Arch
this part of the installation guide explains how to install jura on Arch linux and any Arched based linux distribution that has acces to the AUR  
if you require more information regarding the AUR and installing its packages check out the [Arch Wiki](https://wiki.archlinux.org/title/Arch_User_Repository#Installing_and_upgrading_packages)
***
## Using an AUR helper
The easiest way to install jura is with an AUR helper
1. install your AUR helper of choice (yay, paru or any other AUR helper)
2. use the AUR helper to install jura
```sh
yay jura
```
```sh
paru jura
```
***
## Using pacman and makepkg
this part of the installation guide explains how to install jura using the pacman package manager and the makepkg software
1. make sure you have base-devel and git installed on your system if not you can install it using the command below
```sh
sudo pacman -S base-devel
```
```sh
sudo pacman -S git
```
2. clone the AUR package repository **NOT JURA'S GITHUB REPOSITORY**
```sh
git clone https://aur.archlinux.org/jura.git
```
3. change directories to the directory containing jura's PKGBUILD
```sh
cd jura
```
4. make the package with makepkg
```sh
makepkg
```
5. install jura using pacman or makepkg
```sh
makepkg -sri
```
```sh
sudo pacman -U jura-x:x.x-x-x86_64.pkg.tar.zst
```
change the jura-x:x.x-x86_64.pkg.tar.zst to the package that was build in step 4  
this should install jura on Arch linux and linux distributions based on Arch linux
***
# Installation guide source/github version
1. Install the latest release here https://github.com/Nooberieno/jura/releases/latest  
**CLONING THE REPOSITORY INSTEAD OF DOWNLOADING THE LATEST RELEASE IS AT YOUR OWN RISK**  
2. Extract the tarball
3. Install the dependencies  
   * gcc
   * GNU make 
   * gdb (optional)
4. go to the directory where the tarball was extracted
5. open it in the console
6. run the make command as shown below
```sh
 make
 ```
7. type ./jura in your console and it should open jura
```sh
./jura
```
8. (for if step 6 went wrong or did not work) copy the command below into your terminal
```sh
cc -g jura.c -o jura -Wall -Wextra -pedantic -std=c99
```
***
## from ./jura to jura
this is the guide to use jura in every folder
1. locate your .bashrc file
2. open the file
3. add export PATH="$PATH:path/to/jura" to your .bashrc file
4. replace path/to/jura with the path to the binary created after running the make command
5. type jura into the terminal and it should work
***
# Updating

## Updating through the AUR
this part of the guide tells you how to update jura through the AUR

### Updating with an AUR helper
run the update command for your AUR helper
```sh
yay
```
that should also update the version of jura
***
### Updating with pacman or makepkg
1. change directories to the directory where you cloned the AUR repository
2. pull the changes from the AUR repository
```sh
git pull
```
3. make the newer version of the jura package
```sh
makepkg
```
4. update the package with pacman or makepkg
```sh
makepkg -sri
```
```sh
sudo pacman -U jura-x:x.x-x-x86_64.pkg.tar.zst
```
change the jura-x:x.x-x86_64.pkg.tar.zst to the package that was build in step 3  
***
## updating from source/github
there is not really an easy way to update if you installed jura from source/github  
if you want a newer version you will need to follow the installation guide again for a newer version
***

