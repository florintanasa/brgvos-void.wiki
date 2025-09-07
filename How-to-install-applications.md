Packages manager for `xbs`
Using `xbs` packages manager:

* in console:

```bash
sudo xbps-install -S <name_package>
```

* or the GUI - OctoXBPS

Flatapak
Using `flatpak`:  
We can search the applications on https://flathub.org/, and then we can install manually:

```bash
flatpak install flathub org.gnome.gitlab.somas.Apostrophe
```

Or we can use `gnome-software` Software Gui.

|                        OctoXBPS                             |                        Software                           |
|:-----------------------------------------------------------:|:-------------------------------------------------------------:|
|![octoXBPS](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/screenshot_octoxbps.png)|![Aplications](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/screenshot_app.png)|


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