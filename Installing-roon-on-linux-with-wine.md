# Installing roon on Linux with wine

[roon](https://roonlabs.com/)  has no native linux remote client yet, but I hope they will bring us one in the future. Nevertheless, there is a possibility to install it with the help of [wine](https://www.winehq.org/)  under linux. For further information read the [active thread](https://community.roonlabs.com/t/ubuntu-17-10-64bit-roonserver-with-roon-on-wine/37520) at the roon community forum.

There are some advantages to installing the windows version over installing it on portable Android or Apple devices:
* Export your music files with the roon provided metadata
* Export your music library to an excel file
* Adding convolution files
* Editing with keyboard and mouse
* Bigger Screen

After the installation you should have a working roon remote, server and endpoint. The main interest would be the remote (I think most roon users will run a separate roon core). Server and endpoint of the full version are not tested yet, but should also work.

![Roon on Linux Screenshot](https://github.com/florib779/Roon/blob/master/screenshot.jpg)


Roon remote was tested under the following distributions:
* [Arch Linux LXDE desktop](#instructions-for-arch-based-distributions)
* Debian Buster XFCE 4.12 desktop
* Fedora 27 Gnome desktop
* [Linux Mint 18.3 Cinnamon desktop (roon 64 bit)](#instructions-for-ubuntu-based-distributions-roon-64-bit)
* [Linux Mint 18.3 Cinnamon desktop (roon 32 bit)](#instructions-for-ubuntu-based-distributions-roon-32-bit)
* OpenSuse (roon 32/64 bit)

## General notes
* Thanks to Alan McLeod who gave me the inducement with [his post](https://community.roonlabs.com/t/roon-control-linux/23081/13) to give wine another try.
* Thanks to evand who added the Arch Linux instructions (which I adjusted a bit to make the document more consistent).
* Roon requires OpenGL 3.0 to run the remote ui. Maybe you have to install some graphic drivers.
* Replace `user` everywhere with your username on your machine.
* Uninstall all previous versions of wine and any packages depend on it. Also delete or rename your wine folder if exists: `/home/user/.wine` (should not be really necessary, because you will create a new wine folder).

## Instructions for Arch based distributions
1. Ensure 32 bit libraries are enabled:
    1. https://wiki.archlinux.org/index.php/multilib
1. Create a directory:
    1. `mkdir /home/user/WinRoon`
1. Create the Wine instance:
    1. `env WINEPREFIX=/home/user/WinRoon WINEARCH=win32 wine wineboot`
1. Set the Windows version to Win7:
    1. `env WINEPREFIX=/home/user/WinRoon winecfg`
1. Install .Net 4.5:
    1. `env WINEPREFIX=/home/user/WinRoon winetricks dotnet45`
1. Install Roon (previously downloaded)
    1. `env WINEPREFIX=/home/user/WinRoon wine ~/Downloads/RoonInstaller.exe`
1. To run it use the following (with the correct path to your username (mine is x)
    1. `env WINEPREFIX=/home/user/WinRoon/ wine /home/user/WinRoon/drive_c/users/user/Local\ Settings/Application\ Data/Roon/Application/Roon.exe`


To launch it via Roon's desktop icon right click on it and paste in the above line in the Command entry dialogue (see screenshot below):

![](https://github.com/florib779/Roon/blob/master/menu_edit_arch_linux.png)

## Instructions for ubuntu based distributions (roon 64 bit)

The following instructions are for ubuntu based distributions only (debian could be working too).
1. If your system is 64 bit, enable 32 bit architecture:
    1. `sudo dpkg --add-architecture i386`
1. Install the wine repository:
    1. `wget -nc https://dl.winehq.org/wine-builds/Release.key`
    1. `sudo apt-key add Release.key`
    1. `sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ xenial main'`
        1. “xenial” is the distribution release. Could be something else. Here is a list of other releases: https://wiki.ubuntu.com/Releases
1. Refresh your package cache:
    1. `sudo apt update`
1. Install [wine](https://www.winehq.org/)  and [winetricks](https://github.com/Winetricks/winetricks):
    1. `sudo apt-get install --install-recommends winehq-devel`
    1. `sudo wget http://winetricks.org/winetricks -O /usr/bin/winetricks`
        1. This command will overwrite your existing winetricks. Most distributions provide an older version of winetricks, which will not work. If you update winetricks with your package manager in the future, this update will overwrite your manually added winetricks.
1. Create a new wine directory (especially for roon):
    1. `env WINEPREFIX=/home/user/WinRoon WINEARCH=win64 wine wineboot`
1. Open the configuration of wine and choose “Windows 7”:
    1. `env WINEPREFIX=/home/user/WinRoon winecfg`
1. [Download](http://download.roonlabs.com/builds/RoonInstaller64.exe) roon 64bit version.
1. Choose your created wine environment and install roon from your Download-Folder:
    1. `env WINEPREFIX=/home/user/WinRoon wine /home/user/Download-Folder/RoonInstaller64.exe`
1. Install .net from Microsoft (a dependency of roon):
    1. `env WINEPREFIX=/home/user/WinRoon winetricks dotnet45`
    1. There will be asked some questions about registration keys - I always answered “yes”, but I think it doesn’t really matter.
1. Set your windows version again to “Windows 7” (changed through the installation process of dotnet):
    1. `env WINEPREFIX=/home/user/WinRoon winecfg`
1. Start your fresh installed roon:
    1. `env WINEPREFIX=/home/user/WinRoon wine /home/user/WinRoon/drive_c/users/user/Local\ Settings/Application\ Data/Roon/Application/Roon.exe`
1. After installation you should create or edit the start menu entry. The shortcut created by the first installation of roon will not work after future updates of roon.
    1. `~/.local/share/applications/wine/Programs/Roon.desktop` (should be right for ubuntu based distributions). 

```
[Desktop Entry]

Name=Roon

Exec=env WINEPREFIX="/home/user/WinRoon" wine C:\\\\windows\\\\command\\\\start.exe /Unix /home/user/WinRoon/dosdevices/c:/users/user/Start\\ Menu/Programs/Roon.lnk

Type=Application

StartupNotify=true

Path=/home/user/WinRoon/dosdevices/c:/users/user/Local Settings/Application Data/Roon/Application

Icon=93CE_Roon.0

StartupWMClass=roon.exe
```

## Instructions for ubuntu based distributions (roon 32 bit)

The following instructions are for ubuntu based distributions only (debian could be working too).
1. If your system is 64 bit, enable 32 bit architecture:
    1. `sudo dpkg --add-architecture i386`
1. Install the wine repository:
    1. `wget -nc https://dl.winehq.org/wine-builds/Release.key`
    1. `sudo apt-key add Release.key`
    1. `sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ xenial main'`
        1. “xenial” is the distribution release. Could be something else. Here is a list of other releases: https://wiki.ubuntu.com/Releases
1. Refresh your package cache:
    1. `sudo apt update`
1. Install wine and winetricks:
    1. `sudo apt-get install --install-recommends winehq-stable`
1. Create a new wine directory (especially for roon):
    1. `env WINEPREFIX=/home/user/WinRoon WINEARCH=win32 wine wineboot`
1. Open the configuration of wine and choose “Windows 7”:
    1. `env WINEPREFIX=/home/user/WinRoon winecfg`
1. [Download](http://download.roonlabs.com/builds/RoonInstaller.exe) roon 32bit version.
1. Choose your created wine environment and install roon from your Download-Folder:
    1. `env WINEPREFIX=/home/user/WinRoon wine /home/user/Download-Folder/RoonInstaller.exe`
1. Install .net from Microsoft (a dependency of roon):
    1. `env WINEPREFIX=/home/user/WinRoon winetricks dotnet45`
      1. There will be asked some questions about registration keys - I always answered “yes”, but I think it doesn’t really matter.
      1. Installation process will take a while and there will be installed a lot of things. I had to restart the installation after manually downloading some dependencies to the wine temp-folder.
1. Start your roon installation:
    1. `env WINEPREFIX=/home/user/WinRoon wine /home/user/WinRoon/drive_c/users/user/Local\ Settings/Application\ Data/Roon/Application/Roon.exe`
1. After installation you should create or edit the start menu entry. After installation you should create or edit the start menu entry. The shortcut created by the first installation of roon will not work after future updates of roon.
    1. `~/.local/share/applications/wine/Programs/Roon.desktop` (should be right for ubuntu based distributions).


```
[Desktop Entry]

Name=Roon

Exec=env WINEPREFIX="/home/user/WinRoon" wine C:\\\\windows\\\\command\\\\start.exe /Unix /home/user/WinRoon/dosdevices/c:/users/user/Start\\ Menu/Programs/Roon.lnk

Type=Application

StartupNotify=true

Path=/home/user/WinRoon/dosdevices/c:/users/user/Local Settings/Application Data/Roon/Application

Icon=93CE_Roon.0

StartupWMClass=roon.exe
```