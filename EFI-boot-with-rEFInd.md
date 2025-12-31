# EFI harddisk install with rEFInd efi bootmanger

- create gpt partitions with gdisk

use gdisk (part of gptfdisk package) to create the GPT partitions. here /dev/nvme0n1 is the disk. as an alternative to gdisk fdisk from util-linux package (that's the standard fdisk implementation on most other distros, on sabotage the default is busybox fdisk) can be used instead, but gdisk is recommended and used for this guide.
```
    $ gdisk /dev/nvme0n1
```
- create a partion for efi by typing n of size about 256M and typing hex code ef00 to make the partition type EFI system partition

- (optional but recommended) create swap partition (hex code 8200) type "Linux swap" - size should be 1-2x amount of physical RAM

- create the root partition next by typing n in the prompt and typing hex code 8300 for Linux filesystem type

- write the gpt partitions to the disk by typing w and following the prompts.

after writing the partitions, output from `fdisk -l` (or gdisk's "p" - print partition table) should look similar to the following, depending on your previous choices:
```
Device            Start        End    Sectors   Size Type
/dev/nvme0n1p1     2048     534527     532480   260M EFI System
/dev/nvme0n1p2   534528     567295      32768    16M Microsoft reserved
/dev/nvme0n1p3   567296   17344511   16777216     8G Linux swap
/dev/nvme0n1p4 17344512 xxxxxxxxxx  xxxxxxxxx xxx.xG Linux filesystem
```

- format the efi system partition (here /dev/nvme0n1p1) as fat32
```
    $ mkfs.vfat /dev/nvme0n1p1
```
- format the root partition for example as ext4 and mount it. Lets call the mountpoint $ROOT
```
    $ mkfs.ext4 /dev/nvme0n1p4
    $ mkdir /mnt/root
    $ mount /dev/nvme0n1p4 /mnt/root
    $ export ROOT=/mnt/root
```

- mount the efi system partition for /boot in $ROOT/boot
```
    $ mount /dev/nvme0n1p1 $ROOT/boot
```

- build stage1 chroot into $ROOT or copy existing rootfs contents via `cp -a` - which preserves permissions, symlinks, and structure

- install kernel (or e.g. latest LTS kernel kernel61)
```
    $ butch install kernel61
```
alternatively, you can copy $ROOT/opt/kernel61/boot contents from a previous build to there.

- download refind from https://sourceforge.net/projects/refind/files/0.14.2/refind-bin-0.14.2.zip/download and unzip it and copy the refind_x64.efi binary
```
    $ unzip refind-bin-0.14.2.zip
    $ cd refind-bin-0.14.2/refind
    $ mkdir -p /boot/efi/refind
    $ cp refind_x64.efi /boot/efi/refind/
    $ touch /boot/efi/refind/refind.conf

```
- put something like the following in refind.conf where /dev/nvme0n1p4 is the root device

```
    menuentry "Sabotage" {
            loader  /vmlinuz
            options "root=/dev/nvme0n1p4 rw"
    }
```

- now boot to efi boot menu and select the options
