## NVIDIA driver
If we install NVIDIA driver, we loose Wayland session and remain only Xorg.
To install NVIDIA driver is necessary to add repository non-free:  
```bash
sudo xbps-install -S void-repo-nonfree
# update the packages
sudo xbps-install -Su
# search for the drivers
xbps-query -Rs nvidia
# check your card at NVIDIA site https://www.nvidia.com/en-us/geforce/drivers/ what version of driver needs
# at mine 580, so the last driver is good
# install the driver
sudo xbps-install nvidia
```
Edit a config file to tell the kernel do not load nouveau and load only nvidia with some options and parameters:

```bash
sudo nano /etc/modprobe.d/nvidia.conf
```
and next lines and save:

```txt
# not load nouveau driver
blacklist nouveau
# set drm for nvidia
options nvidia-drm modeset=1
# without this I have black screen on console tty
options nvidia-drm fbdev=1
# preserve video memory after suspend
options nvidia NVreg_PreserveVideoMemoryAllocations=1
options nvidia NVreg_TemporaryFilePath=/var/tmp
```

After that, the Plymouth not work.

## Enable your locale

ISO file en_US have only English USA locales enabled and the ISO file ro_RO, start with 28.08.2025, have ro_RO and en_US locales enabled.  
If you download en_US version, and if you wish to add your locale, run next commands:
  
```bash
sudo nano /etc/default/libc-locales
# thn uncomment your locales language and save with Ctrl+s and quit with Ctrl+x
# reconfigure all packages
sudo xbps-reconfigure -a -f
# then is better to reboot
# now you can set Gnome your locale
# if you wish to set your language to be system language
# set LANG=xxxx în /etc/locale.conf
sudo nano /etc/locale.conf
# after this set your languages, expl. for Romanian language
# LANG=ro_RO.UTF-8
# then save with Ctrl+s and quit with Ctrl+x
# then reboot
```

## How to install applications

Using `xbs` packages manager:

* in console:

```bash
sudo xbps-install -S <name_package>
```

* or the GUI - OctoXBPS

Using `flatpak`:  
We can search the applications on https://flathub.org/, and then we can install manually:

```bash
flatpak install flathub org.gnome.gitlab.somas.Apostrophe
```

Or we can use `gnome-software` Software Gui.

|                        OctoXBPS                             |                        Software                           |
|:-----------------------------------------------------------:|:-------------------------------------------------------------:|
|![octoXBPS](./screenshots/screenshot_octoxbps.png "octoXBPS")|![Aplications](./screenshots/screenshot_app.png "Applications")|


Using `nix` packages manager:
```bash
# install nix packages manager
sudo xbps-install -S nix
# enable the nix service
sudo ln -s /etc/sv/nix-daemon /var/service/
# start the nix service
sudo sv up nix-daemon
# check the states of the services
sudo vsv
# load the profile without logout-login
source /etc/profile
# add the channels
nix-channel --add https://nixos.org/channels/nixpkgs-unstable unstable
nix-channel --add https://nixos.org/channels/nixos-25.05 nixpkgs
# update the chanels
nix-channel --update
# check the list with channels 
nix-channel --list
# add the dir were is nix application in .bash_profile
echo 'export XDG_DATA_DIRS="$HOME/.nix-profile/share:$XDG_DATA_DIRS"' >> ~/.bash_profile
# add the dir were is nix application in .profile
echo 'export XDG_DATA_DIRS="$HOME/.nix-profile/share:$XDG_DATA_DIRS"' >> ~/.profile
# example to install - pgmodeler
nix-env -iA nixpkgs.pgmodeler
# start the application
pgmodeler
```
Using `xbps-src` to install from sources.  
Some packages exist only in source repository, like google-chrome. 

```bash
git clone https://github.com/void-linux/void-packages.git
cd void-package
./xbps-src binary-bootstrap
# some packages is nonfree like google-chrome
echo XBPS_ALLOW_RESTRICTED=yes >> etc/conf
# build the package
./xbps-src pkg google-chrome  
# install the package
sudo xbps-install -R hostdir/binpkgs/nonfree google-chrome
```