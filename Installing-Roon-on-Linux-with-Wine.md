# Installing Roon on Linux with Wine

[Roon](https://roonlabs.com/)  has no native Linux remote client yet, but I hope they will bring us one in the future. Nevertheless, there is a possibility to install it with the help of [Wine](https://www.winehq.org/)  under Linux. For further information read the [active thread](https://community.roonlabs.com/t/ubuntu-17-10-64bit-roonserver-with-roon-on-wine/37520) at the Roon community forum.

There are some advantages to installing the Windows version over installing it on portable Android or Apple devices:
* Export your music files with the Roon provided metadata
* Export your music library to an excel file
* Adding convolution files
* Editing with keyboard and mouse
* Bigger Screen

After the installation you should have a working Roon remote, server and endpoint. The main interest would be the remote (I think most Roon users will run a separate Roon core). Server and endpoint of the full version are not tested yet, but should also work.

![Roon on Linux Screenshot](https://github.com/florib779/Roon/blob/master/screenshot.jpg)

**Update:** spockfish has written a [script](https://github.com/RoPieee/roon-on-wine) that automates the installation process. This should be superfluous instructions below.


This instructions were tested under the following distributions:
* [Arch Linux LXDE desktop / Manjaro KDE desktop (32 bit)](#instructions-for-arch-based-distributions)
* Debian Buster XFCE 4.12 desktop
* Fedora 27 Gnome desktop
* [Ubuntu/Linux Mint 18.3 Cinnamon desktop (Roon 64 bit)](#instructions-for-ubuntu-based-distributions-roon-64-bit)
* [Ubuntu/Linux Mint 18.3 Cinnamon desktop (Roon 32 bit)](#instructions-for-ubuntu-based-distributions-roon-32-bit)
* OpenSuse (Roon 32/64 bit)

## General notes
* Thanks to Alan McLeod who gave me the inducement with [his post](https://community.roonlabs.com/t/roon-control-linux/23081/13) to give wine another try.
* Thanks to evand who added the Arch Linux instructions (which I adjusted a bit to make the document more consistent).
* Roon requires OpenGL 3.0 to run the remote ui. Maybe you have to install some graphic drivers.
* `~` is your user directory. All code lines (except those to start the program and the menu entry) in this document should work without any modifications. If not replace `~` with `/home/user`, while "user" stands for your username.
* Uninstall all previous versions of Wine and any packages depend on it. Also delete or rename your wine folder if exists: `~/.wine` (should not be really necessary, because you will create a new wine folder).

## Instructions for Arch based distributions
1. Ensure 32 bit libraries are enabled:
    1. https://wiki.archlinux.org/index.php/multilib
1. Create the Wine instance:
    1. `env WINEPREFIX=~/WinRoon WINEARCH=win32 wine wineboot`
1. Set the Windows version to Windows 7:
    1. `env WINEPREFIX=~/WinRoon winecfg`
1. Install .Net 4.5:
    1. `env WINEPREFIX=~/WinRoon winetricks dotnet45`
1. Install Roon (previously downloaded)
    1. `env WINEPREFIX=~/WinRoon wine ~/Downloads/RoonInstaller.exe`
1. To run it use the following (replace **user** with your user name)
    1. `env WINEPREFIX=~/WinRoon/ wine ~/WinRoon/drive_c/users/user/Local\ Settings/Application\ Data/Roon/Application/Roon.exe`


To launch it via Roon's desktop icon right click on it and paste in the above line in the Command entry dialogue (see screenshot below):

![](https://github.com/florib779/Roon/blob/master/menu_edit_arch_linux.png)

## Instructions for Ubuntu based distributions (Roon 64 bit)

The following instructions are for Ubuntu based distributions only (Debian could be working too).
1. If your system is 64 bit, enable 32 bit architecture:
    1. `sudo dpkg --add-architecture i386`
1. Install the Wine repository:
    1. `wget -nc https://dl.winehq.org/wine-builds/Release.key`
    1. `sudo apt-key add Release.key`
    1. `sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ xenial main'`
        1. “xenial” is the Ubuntu distribution release. Could be something else. Here is a list of other releases: https://wiki.ubuntu.com/Releases
1. Refresh your package cache:
    1. `sudo apt update`
1. Install [Wine](https://www.winehq.org/)  and [Winetricks](https://github.com/Winetricks/winetricks):
    1. `sudo apt-get install --install-recommends winehq-devel`
    1. `sudo wget http://winetricks.org/winetricks -O /usr/bin/winetricks`
        1. This command will overwrite your existing Winetricks. Most distributions provide an older version of Winetricks, which will not work. If you update Winetricks with your package manager in the future, this update will overwrite your manually added Winetricks.
1. Create a new Wine directory (especially for Roon):
    1. `env WINEPREFIX=~/WinRoon WINEARCH=win64 wine wineboot`
1. Open the configuration of Wine and choose “Windows 7”:
    1. `env WINEPREFIX=~/WinRoon winecfg`
1. [Download](http://download.roonlabs.com/builds/RoonInstaller64.exe) Roon 64bit version.
1. Choose your created Wine environment and install Roon from your Download-Folder:
    1. `env WINEPREFIX=~/WinRoon wine ~/Downloads/RoonInstaller64.exe`
1. Install .net from Microsoft (a dependency of Roon):
    1. `env WINEPREFIX=~/WinRoon winetricks dotnet45`
    1. There will be asked some questions about registration keys - I always answered “yes”, but I think it doesn’t really matter.
1. Set your Windows version again to “Windows 7” (changed through the installation process of dotnet):
    1. `env WINEPREFIX=~/WinRoon winecfg`
1. Start your fresh installed Roon (replace **user** with your user name):
    1. `env WINEPREFIX=~/WinRoon wine ~/WinRoon/drive_c/users/user/Local\ Settings/Application\ Data/Roon/Application/Roon.exe`
1. After installation you should create or edit the start menu entry. The shortcut created by the first installation of Roon will not work after future updates of Roon.
    1. `~/.local/share/applications/wine/Programs/Roon.desktop` (should be right for Ubuntu based distributions). 

```
[Desktop Entry]

Name=Roon

Exec=env WINEPREFIX="/home/user/WinRoon" wine C:\\\\windows\\\\command\\\\start.exe /Unix ~/WinRoon/dosdevices/c:/users/user/Start\\ Menu/Programs/Roon.lnk

Type=Application

StartupNotify=true

Path=/home/user/WinRoon/dosdevices/c:/users/user/Local Settings/Application Data/Roon/Application

Icon=93CE_Roon.0

StartupWMClass=roon.exe
```

## Instructions for Ubuntu based distributions (Roon 32 bit)

The following instructions are for Ubuntu based distributions only (Debian could be working too).
1. If your system is 64 bit, enable 32 bit architecture:
    1. `sudo dpkg --add-architecture i386`
1. Install the Wine repository:
    1. `wget -nc https://dl.winehq.org/wine-builds/Release.key`
    1. `sudo apt-key add Release.key`
    1. `sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ xenial main'`
        1. “xenial” is the distribution release. Could be something else. Here is a list of other releases: https://wiki.ubuntu.com/Releases
1. Refresh your package cache:
    1. `sudo apt update`
1. Install Wine and Winetricks:
    1. `sudo apt-get install --install-recommends winehq-stable`
1. Create a new wine directory (especially for Roon):
    1. `env WINEPREFIX=~/WinRoon WINEARCH=win32 wine wineboot`
1. Open the configuration of Wine and choose “Windows 7”:
    1. `env WINEPREFIX=~/WinRoon winecfg`
1. [Download](http://download.roonlabs.com/builds/RoonInstaller.exe) Roon 32bit version.
1. Choose your created Wine environment and install Roon from your Download-Folder:
    1. `env WINEPREFIX=~/WinRoon wine ~/Downloads/RoonInstaller.exe`
1. Install .net from Microsoft (a dependency of Roon):
    1. `env WINEPREFIX=~/WinRoon winetricks dotnet45`
      1. There will be asked some questions about registration keys - I always answered “yes”, but I think it doesn’t really matter.
      1. Installation process will take a while and there will be installed a lot of things. I had to restart the installation after manually downloading some dependencies to the wine temp-folder.
1. Start your Roon installation (replace **user** with your user name):
    1. `env WINEPREFIX=~/WinRoon wine ~/WinRoon/drive_c/users/user/Local\ Settings/Application\ Data/Roon/Application/Roon.exe`
1. After installation you should create or edit the start menu entry. The shortcut created by the first installation of Roon will not work after future updates of Roon.
    1. `~/.local/share/applications/wine/Programs/Roon.desktop` (should be right for Ubuntu based distributions).


```
[Desktop Entry]

Name=Roon

Exec=env WINEPREFIX="/home/user/WinRoon" wine C:\\\\windows\\\\command\\\\start.exe /Unix ~/WinRoon/dosdevices/c:/users/user/Start\\ Menu/Programs/Roon.lnk

Type=Application

StartupNotify=true

Path=/home/user/WinRoon/dosdevices/c:/users/user/Local Settings/Application Data/Roon/Application

Icon=93CE_Roon.0

StartupWMClass=roon.exe
```