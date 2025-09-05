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
  


![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_005.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_006.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_007.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_008.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_009.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_010.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_011.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_012.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_013.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_014.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_015.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_016.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_017.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_018.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_019.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_020.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_021.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_022.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_023.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_024.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_025.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_026.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_027.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_028.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_029.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_030.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_031.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_032.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_033.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_034.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_035.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_036.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_037.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_038.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_039.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_040.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_041.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_042.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_043.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_044.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_045.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_046.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_047.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_048.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_049.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_050.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_051.png)
![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_052.png)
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


