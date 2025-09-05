# Welcome to the BRGV-OS wiki!

BRGV-OS is based on Void Linux, is a custom Void Linux based distribution.

## Install BRGV-OS using btrfs file system.

The installation process is described for a virtual machine that does not contain another operating system, similar to a real machine. If the machine does contain another operating system, special care must be taken not to delete the `EFI` partition formatted as `VFAT`, or other partitions formatted as `NTFS`. Additionally, if the computer has a `Linux` system, extra caution is required to avoid reformatting the `SWAP` partition, as it would be assigned a new `UUID`, causing boot issues on certain `Linux` distributions that rely on the `SWAP` partition for hibernation recovery. Obviously, we must avoid damaging any partition that we do not intend to use for `BRGV-OS`.

After booting the `BRGV-OS` live ISO image, the installation process on the hard disk can begin. Upon startup, the user **brgvos** is logged in automatically. The live image includes two users: **root** and **brgvos**, both with the login password **voidlinux**.

To start the installation, open a terminal and enter:

```bash
sudo brgvos-installer
```

Installation can also be performed from the `tty` console, where the installation details can be viewed in `tty8`. However, it is necessary to stop the `Gnome` graphical interface first, because `gdm` runs on `tty7` while `tty8` also runs `Gnome`. This means we won’t be able to see the details within the `Gnome` graphical environment. To stop `Gnome` is necessary to stop `gdm`, run:

```bash
sudo vsv stop gdm
```

Then switch to `tty1` with `ALT+F1`, where you will automatically enter the console, and start the installation process from there.
The installation process is the same whether started from `Gnome` or the `tty` console.
The following screenshots of the installation process will be taken from the console.

