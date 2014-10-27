installing sabotage on a hard disk is conceptually equivalent to what is described in [bootstrap-to-hd-image](bootstrap-to-hd-image)

you have to
- create the partitions
- format them
- copy the rootfs (including kernel! - you have to build it explicitly)
- install the bootloader

to do so, you should have full exclusive access to the harddrive.
this may be accomplished by attaching (e.g. external usb case) the target HD to another linux PC
or by booting the PC with the HD using an existing live CD/pendrive (e.g. an old ubuntu CD lying around) or similar which has basic tools like fdisk (and if you want to encrypt the root partition, with cryptsetup and luks support) available.

## Run-down for MBR installation
- use fdisk to create a 100 MB boot partition, followed by the root partition and optionally a swap partition and mark the boot partition as bootable
- format the boot partition with ext3 and mount it
- format the root partition with ext4 and mount it
- copy the contents of /boot from the sabotage rootfs to the boot mount
- copy the contents of the sabotage rootfs to the root mount (with cp -a to prevent symlinks)
- edit extlinux.conf on the boot mount and point the kernel to boot from the root partition (if done as described, usually /dev/sda2)
- unmount both mounts
- dd mbr.bin (ships with extlinux) to what is to become /dev/sda in the final sys (use with the same options as in utils/write-hd-image.sh)
- run extlinux -i on the partition that is to become the root partition