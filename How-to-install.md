# Install BRGV‐OS using btrfs file system

## Important

The installation process is described for a virtual machine that does not contain another operating system, similar to a real machine. If the machine does contain another operating system, special care must be taken not to delete the `EFI` partition formatted as `VFAT`, or other partitions formatted as `NTFS`. Additionally, if the computer has a `Linux` system, extra caution is required to avoid reformatting the `SWAP` partition, as it would be assigned a new `UUID`, causing boot issues on certain `Linux` distributions that rely on the `SWAP` partition for hibernation recovery. Obviously, we must avoid damaging any partition that we do not intend to use for `BRGV-OS`.

## Installation in console

After booting the `BRGV-OS` live ISO image, the installation process on the hard disk can begin. Upon startup, the user **brgvos** is logged in automatically. The live image includes two users: **root** and **brgvos**, both with the login password **voidlinux**.  

|        Boot BRGV-OS Live image             |         Stop `gdm` and `Gnome DE`            |
|:------------------------------------------:|:--------------------------------------------:|
|![Boot BRGV-OS Live image](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_001.png)|![Stop `gdm` and `Gnome DE`](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_002.png)|

To start the installation, open a terminal and enter:

```bash
sudo brgvos-installer
```

Installation can also be performed from the `tty` console, where the installation details can be viewed in `tty8`. However, it is necessary to stop the `Gnome` graphical interface first, because `gdm` runs on `tty7` while `tty8` runs `Gnome`. This means we won’t be able to see the details within the `Gnome` graphical environment. To stop `Gnome` is necessary to stop `gdm`, run:

```bash
sudo vsv stop gdm
```

Then switch to `tty1` with `ALT+F1`, where you will automatically enter the console, and start the installation process from there.
The installation process is the same whether started from `Gnome` or the `tty` console.
The following screenshots of the installation process will be taken from the console.

|  Start the installation  |     Installer welcome message    |
|:------------------------:|:-----------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_003.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_004.png)|  
  
To navigate through the menus, use the arrow keys (`left`, `right`, `up`, `down`) and the Tab key. Selection is made with `Enter` or the `Space-bar`.

To install **BRGV-OS** on a hard disk, it is necessary to complete 13 steps, preferably in the following order:

### 1. Choosing the system keyboard  
Position yourself in the menu window on the `Keyboard` option and press `Enter`. A new window will open where you can select the keyboard layout used by the system. In this case, select `us` and confirm the choice by pressing Enter.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_005.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_006.png)|

### 2. Checking network functionality  
Next, check the network functionality by navigating to the `Network` menu in the window and pressing Enter. A new window will open informing you that the network is functioning—assuming the computer is connected to a network with a DHCP server. If the network has no DHCP or the network card is not configured, manual setup will be required, preferably using the `nmtui` utility.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_007.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_008.png)|

### 3. Choosing the installation source  
To select the installation source, choose `Source` from the installation menu window and press Enter. A new window will open where you select `Local` to install packages from the ISO image. The `Network` option should only be used if you want to download core packages from the internet. In this case, to have a system identical to the `Live` image, choose `Local`.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_009.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_010.png)|

### 4. Selecting the repository  
To choose the repository closest to your location with the fastest download speed, select `Mirror` from the menu window and press Enter. A window with information will open; after reviewing it, press Enter to continue. A new window will appear where you select your continent based on location and confirm with Enter. 

|                     |                     |                     |
|:-------------------:|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_011.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_012.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_013.png)|

This action opens another window listing servers for the selected continent. Choose one and confirm with Enter. A window will then inform you that the installation repository will be changed. Confirm by pressing Enter. After confirmation, a window will appear showing your connection speed and that the update took place. Press Enter to continue.

|                     |                     |                     |
|:-------------------:|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_014.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_015.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_016.png)|

### 5. Setting the system name  
Select `Hostname` from the menu window and confirm with Enter. A new window will open where you set the system’s name and confirm with Enter.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_017.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_018.png)|

### 6. Establishing system localization  
To set the system language, select `Locale` from the menu window and press Enter. A new window will open where you choose the system language. In this case, en_US.UTF-8 (English USA) was selected.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_019.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_020.png)|

### 7. Setting the Time Zone  
To select the time zone where our machine is located, choose `Timezone` and press `enter`. A new window will open where you select the corresponding continent and press `enter`. Next, another window will open where you select the capital city of the desired time zone's country and confirm by pressing `enter`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_021.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_022.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_023.png)|

### 8. Setting the Root User Password  
To set the system administrator’s password, known as root, select `RootPassword` from the menu window and press `enter`. A new window will open where you enter the password and confirm it by pressing `enter`. You will then be asked to re-enter the password to confirm; press `enter` again.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_024.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_025.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_026.png)|

### 9. Setting the System User  
To set up the user account, select `UserAccount` and confirm by pressing `Enter`. A dialog window will open where you will set the username for login, then confirm with `Enter`. Next, another window will open to enter the display name, typically the user's real name, and confirm with `Enter`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_027.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_028.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_029.png)|

Then, you'll need to enter the user’s login password and confirm with `Enter`. A new window will prompt you to re-enter the password for confirmation; press `Enter` again. After confirmation, another window will open to set the groups that the user belongs to and confirm with `Enter`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_030.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_031.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_032.png)|

### 10. Installing the Bootloader  
The bootloader is the program that helps us start the system. To install it, select `BootLoader` and confirm with the `Enter` key. A new window will open where you select the disk on which the bootloader will be installed; in this case, there is only one disk, so the choice is straightforward :). Confirm the action with `Enter`. Then, a new window will open to confirm that you want to install the graphical version of the bootloader for easier use.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_033.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_034.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_035.png)|

### 11. Partitioning the Hard Drive  
Since the hard drive needs partitioning, select `Partition` from the menu window and confirm with the `Enter` key. A window will open where you select the hard drive to be partitioned, in this case `/dev/vda`, and confirm with `Enter`. Next, you select the utility to be used for partitioning. For simplicity, choose `cfdisc` and confirm with `Enter`. A window with helpful information will appear; continue by pressing `Enter`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_036.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_037.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_038.png)|

Then, the `cfdisc` utility will launch and prompt you to choose the partition type to use, since the hard drive is new and has no previous partition scheme. Select `gpt`. In the following window, you will proceed to set up the system partitions.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_039.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_040.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_041.png)|

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_042.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_043.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_044.png)|

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_045.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_046.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_047.png)|

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_048.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_049.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_050.png)|

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_051.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_052.png)|



12.



![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_053.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_054.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_055.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_056.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_057.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_058.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_059.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_060.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_061.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_062.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_063.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_064.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_065.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_066.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_067.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_068.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_069.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_070.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_071.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_072.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_073.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_074.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_075.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_076.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_077.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_078.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_079.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_080.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_081.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_082.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_083.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_084.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_085.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_086.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_087.png)


