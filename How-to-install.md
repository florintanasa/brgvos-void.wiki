# Install BRGV‐OS using btrfs file system

## Important

The installation process is described for a virtual machine that does not contain another operating system, similar to a real machine. If the machine does contain another operating system, special care must be taken not to delete the `EFI` partition formatted as `VFAT`, or other partitions formatted as `NTFS` used by Windows system. Additionally, if the computer has a `Linux` system, extra caution is required to avoid reformatting the `SWAP` partition, as it would be assigned a new `UUID`, causing boot issues on certain `Linux` distributions that rely on the `SWAP` partition for hibernation recovery. Obviously, we must avoid damaging any partition that we do not intend to use for `BRGV-OS`.  
A better idea is to test first on virtual machine then move on real machine.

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
Position yourself in the menu window on the `Keyboard` option and press `Enter`. A new window will open where you can select the keyboard layout used by the system. In this case, select `us` and confirm the choice by pressing `Enter`.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_005.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_006.png)|

### 2. Checking network functionality  
Next, check the network functionality by navigating to the `Network` menu in the window and pressing `Enter`. A new window will open informing you that the network is functioning—assuming the computer is connected to a network with a `DHCP` server. If the network has no `DHCP` or the network card is not configured, manual setup will be required, preferably using the `nmtui` utility.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_007.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_008.png)|

### 3. Choosing the installation source  
To select the installation source, choose `Source` from the installation menu window and press `Enter`. A new window will open where you select `Local` to install packages from the `ISO` image. The `Network` option should only be used if you want to download core packages from the internet. In this case, to have a system identical to the `Live` image, choose `Local`.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_009.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_010.png)|

### 4. Selecting the repository  
To choose the repository closest to your location with the fastest download speed, select `Mirror` from the menu window and press `Enter`. A window with information will open; after reviewing it, press `Enter` to continue. A new window will appear where you select your continent based on location and confirm with `Enter`. 

|                     |                     |                     |
|:-------------------:|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_011.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_012.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_013.png)|

This action opens another window listing servers for the selected continent. Choose one and confirm with `Enter`. A window will then inform you that the installation repository will be changed. Confirm by pressing `Enter`. After confirmation, a window will appear showing your connection speed and that the update took place. Press `Enter` to continue.

|                     |                     |                     |
|:-------------------:|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_014.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_015.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_016.png)|

### 5. Setting the system name  
Select `Hostname` from the menu window and confirm with `Enter`. A new window will open where you set the system’s name and confirm again with `Enter`.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_017.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_018.png)|

### 6. Establishing system localization  
To set the system language, select `Locale` from the menu window and press `Enter`. A new window will open where you choose the system language. In this case, `en_US.UTF-8` (English USA) was selected.

|                     |                     |
|:-------------------:|:-------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_019.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_020.png)|

### 7. Setting the Time Zone  
To select the time zone where machine is located, choose `Timezone` and press `Enter`. A new window will open where select the corresponding continent and press `Enter`. Next, another window will open where you select the capital city of the desired time zone's country and confirm by pressing `Enter`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_021.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_022.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_023.png)|

### 8. Setting the Root User Password  
To set the system administrator’s password, known as `root`, select `RootPassword` from the menu window and press `Enter`. A new window will open where you enter the password and confirm it by pressing `Enter`. You will then be asked to re-enter the password to confirm; press `Enter` again.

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
The partition scheme for the `32G` hard drive will be as follows:

* `1G` for `/boot/efi`, the partition type will be `EFI system`;
* `4G` for `swap`, the partition type will be `Linux swap`;
* `27G` for `/`, the partition type will be `Linux filesystem`;

Since the hard drive needs partitioning, select `Partition` from the menu window and confirm with the `Enter` key. A window will open where you select the hard drive to be partitioned, in this case `/dev/vda`, and confirm with `Enter`. Next, select the utility to be used for partitioning. For simplicity, choose `cfdisc` and confirm with `Enter`. A window with helpful information will appear; continue by pressing `Enter`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_036.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_037.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_038.png)|

Then, the `cfdisc` utility will launch and prompt to choose the partition type to use, since the hard drive is new and has no previous partition scheme. Select `gpt`. In the following window, will proceed to set up the system partitions. A new partition will be created by selecting `New` from the menu.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_039.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_040.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_041.png)|

The partition size will be `1G`. Change the partition type by selecting `Type` and then choose `EFI System` from the list; this will be the partition later mounted at `/boot/efi`. Next, create the `swap` partition by selecting `New` again.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_042.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_043.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_044.png)|

The `swap` partition is usually sized at twice the RAM to safely support hibernation. Here, it will be set to `4G`, which is sufficient for this virtual machine's needs. Then select `Type` and pick `Linux swap` from the list.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_045.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_046.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_047.png)|

Next comes the partition to be mounted at `/` (root). It will use the remaining unused space, in this case, `27G`. There’s no need to change its partition type since it’s already set as `Linux filesystem`. To save the partition table, select `Write`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_048.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_049.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_050.png)|

Is need to confirm with `yes` because this operation modifies the existing partition table. Finally, exit the partitioning program by selecting `Quit`.

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_051.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_052.png)|

In the Live image’s `Gnome` graphical interface, there’s a program called `Gparted` that can be used for the same purposes. Additionally, it can resize partitions in cases where the hard drive is shared with other systems or already contains a partition table with data.

### 12. Defining file systems and their mount points
From the menu window, select `Filesystems` and confirm by pressing `Enter`. A new window will open where you select the `/dev/vda1` partition of `1G`, previously defined as `EFI system`, confirming with `Enter`. Then another window will open to choose the file system type, basically how the partition will be formatted. In this case, the partition will be formatted as `vfat` or `FAT32`. Confirm with `Enter`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_053.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_054.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_055.png)|

A new window will appear where is need to specify the mount point as `/boot/efi`. After confirming with `Enter`, a dialog will ask if the user want to format the partition. Confirm by pressing `Enter` on `Yes`.  
Note: If the partition was previously defined and is already used by other operating systems as an `EFI` partition, then deny formatting by selecting `No` with `Enter`. Otherwise, it will be reformatted during installation, making the old system unusable. Next, define the `/dev/vda2` partition sized `4G`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_056.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_057.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_058.png)|

The `/dev/vda2` partition was defined as type `Linux swap`, so select the file system type as `swap`. After confirming with `Enter`, a new window will ask for confirmation to format — confirm with `Enter` on `Yes`.  
Note: If the partition was previously defined and already used by other operating systems as a swap partition, deny formatting by selecting `No` with `Enter`. Otherwise, reformatting changes the partition’s `UUID`, causing boot issues in the old system. Finally, select the last partition `/dev/vda3` sized `27G`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_059.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_060.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_061.png)|

After confirming with `Enter`, a window will open to select the file system type `btrfs`. This option automatically creates the following subvolumes:
* @, which will be mounted at `/`;
* @home, which will be mounted at `/home`;
* @var_log, which will be mounted at `/var/log`;
* @var_lib, which will be mounted at `/var/lib`;
* @snapshots, which will be mounted at `/.snapshots`.

Confirm with `Enter`, then a window will appear where the mount point `/` will be set. Confirm with `Enter` on `Ok`. After confirmation, it will ask again to confirm formatting the partition. Agree by pressing `Enter` on `yes`.

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_062.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_063.png)|

Finalize the step by confirming with `Enter` on `Done`.

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_064.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_065.png)|

### 13. Reviewing selected options and starting installation
To review the options chosen in the previous `12` steps, press `Tab` to select the `Settings` button and confirm with `Enter`. A new window will open showing the list of options input or selected during the installation configuration. Review the options carefully, especially the partitions marked with `1`, which will be formatted. To close this view, press `Enter` on `EXIT`.

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_066.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_067.png)|

Next, select `Install` from the main menu list and confirm with `Enter`. A dialog will appear detailing the partition mounting and which ones will be formatted. Partitions marked as `NEW FILESYSTEM` will be formatted. A warning message in red will inform the user that data on formatted partitions will be lost.

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_068.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_069.png)|

Confirm with `Enter` to begin the actual installation process. You can see installation details in the `tty8` console by pressing `ALT+F8`. To return to the main console at `tty1`, press `ALT+F1`, which will show the installation progress percentage.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_070.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_071.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_072.png)|

After files are copied from the Live image, a window will appear to choose which services should start automatically. Confirm with `Enter`.
Finally, a prompt will ask to reboot into the new system—confirm with `Enter`.

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_073.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_074.png)|

Upon reboot, the `grub` bootloader will appear. During the kernel and service loading sequence, `plymouth` will display the system name and logo.

|                    |                    |
|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_075.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_076.png)|

Once loading finishes, you will be greeted by the `gdm` manager, which handles login and starts the `Gnome` session.
After choosing the user and entering the password created during installation, confirmed with `Enter`, you will enter the Gnome graphical environment.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_077.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_078.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_079.png)|


You can change the theme according to user preference. In this case, switch to `WhiteSurLight` and log out, then log back in to apply the new settings. If a dark theme is preferred, choose `Dark style`.

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_080.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_081.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_082.png)|

|                    |                    |                    |
|:------------------:|:------------------:|:------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_083.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_086.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/Install_087.png)|

This was all steps to install **BRGV-OS** on a virtual machine, but also in real machine is the same steps.
In next step is defined how we can configure the system to use snapper for snapshots backup.

## Install and configure snapper
Btrfs subvolumes are separately mountable file systems within a physical partition.  
Snapshots in Btrfs are a type of subvolume that shares data with another subvolume. They are created using the copy-on-write capabilities of Btrfs, which allows them to be quickly created with minimal disk space usage. Snapshots can be used to capture the state of a file system at a particular point in time and to roll back to a previous state if needed. 
A snapshot is also considered a subvolume, carrying the initial content of the original subvolume. Subvolumes appear as directories and can be manipulated like any other directory, including being renamed or moved.  
One of the primary purposes of subvolumes is to be explicitly included or excluded from snapshots. When using a snapshot to roll back the system, we need to ensure that data such as users' home directories, database server and contents or log files do not get lost or overwritten during a rollback. This is achieved by excluding certain Btrfs subvolumes from snapshots.  
So the next subvolumes are excluded from snapshots:

* `/home`, contains user data;
* `/var/lib`, contains database data and virtual machines;
* `/var/log`, contains logs;
* `/.snapshots`, contains snapshots.

It is necessary to create another config for these submodules (`/home`, `/var/lib`, `/var/log`), as managed separately.

First is necessary to install snapper and second is necessary to configure to be used on BRGV-OS. Also is possible to install snapper-gui a visual application to be used with snapper.

1. Install snapper
Before to install snapper is necessaru to update the system:

```bash
sudo xbps-install -Suy
```
Then install snapper and grub-btrfs, this show the snapshots in grub bootloader.

```bash
sudo xbps-install -S snapper grub-btrfs grub-btrfs-runit
```
After that start the services snapperd and grub-btrfs

```bash 
sudo ln -sf /etc/sv/{snapperd,grub-btrfs} /var/service
```
Check if the services start.

```bash
sudo vsv status snapperd
sudo vsv status grub-btrfs
```
If the answer is something like next message, is ok.

```txt
```
2. Configure snapper
Before to create config file for root partition unmount partion mounted on `/.snapshots` directory and the delete this directory. This is necessary because `snapper create-config` automatically creates a subvolume `.snapshots` with the root subvolume `@` as its parent.

```bash 
sudo umount /.snapshots 
sudo rm -r /.snapshots
```
Next create config file for snapper, named `root` for root directory `/`.

```bash
sudo snapper -c root create-config /
```
Now edit config file `root`.

```bash
sudo nano /etc/snapper/configs/root 
```
Add the your `users` group in next line. This modification give to all users from `users` group the wright to create config and perfom operations with on it.

```txt
ALLOW_GROUPS="users" 
```

Delete /.snapshots subvolume 

```bash
sudo btrfs subvolume delete /.snapshots
```

Create again `/.snapshots` directory.

```bash
sudo mkdir /.snapshots
```

Mount `@snapshots` subvolume on new `/.snapshots` directory, but because this defined on `/etc/fastab` can use next command:

```bash
sudo mount -a
```

Check
```bash
mount | grep snapshots
```

The change the permissions and the grup owner for users acces.

```bash
sudo chmod a+rx /.snapshots
sudo chown :users /.snapshots
```

Verify is exist a snappsots:

```bash
snapper -c root list
```

Create first snapshot:

```bash
sudo snapper -c root create -c timeline -d "First snapshot"
```

Check again the list with snapshots. This time the snapshot create in last command appear in the list.

```bash
snapper -c root list
```

Pepare grub-btrfs:

```bash
sudo /etc/grub.d/41_snapshots-btrfs 
sudo grub-mkconfig -o /boot/grub/grub.cfg 
```

For gui management install `snapper-gui`.  
First create a directory `git`:

```bash
mkdir git
```

Change the work directory:

```bash
cd git
```

Clone the project:

```bash
git clone https://github.com/ricardo-vieira/snapper-gui/
```

Change again the work directory in `snapper-gui`:

```bash 
cd snapper-gui/
```

Install `snapper-gui` using next command:

```bash
sudo python3 setup.py install
```

Start apllication

```
snapper-gui
```

Now the user can see the config file, and snapshots created before.

Some captures screen:

| Status snapperd and grub-btrfs  |   sudo nano /etc/snapper/configs/root   |      mount &#124; grep snapshots           |
|:-------------------------------:|:---------------------------------------:|:------------------------------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_01.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_02.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_03.png)|

|     Before `sudo chown :users /.snapshots`      |     After `sudo chown :users /.snapshots`      |
|:-----------------------------------------------:|:----------------------------------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_04.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_05.png)|


|      Verify is exist a snappsot using cli              |     Verify is exist a snappsot using snapper-gui         |
|:------------------------------------------------------:|:--------------------------------------------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_06.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_09.png)|

|     Pepare grub-btrfs               |         Update grub menu           |
|:-----------------------------------:|:----------------------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_07.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_08.png)|

|      Grub menu modified              |      Snapshot in grub menu              |
|:------------------------------------:|:---------------------------------------:|
|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_10.png)|![alt](https://github.com/florintanasa/brgvos-void/blob/main/screenshots/install/snapper_11.png)|

More info here:  
[Snnaper basic concepts](https://documentation.suse.com/en-us/smart/systems-management/html/snapper-basic-concepts/index.html)  
[Snnaper on archLinux Wiki](https://wiki.archlinux.org/title/Snapper)  
[Other metod to install Voi Linux](https://github.com/Oku-Code/void-linux-guide/blob/main/void-setup-guide.md)  