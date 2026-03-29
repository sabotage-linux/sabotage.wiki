installing sabotage on a hard disk is conceptually equivalent to what is described in [bootstrap-to-hd-image](../wiki/bootstrap-to-hd-image)

check out [squash-tool usage](../wiki/squash-tool-usage) for a different approach to installing sabotage

you have to
- create the partitions
- format them
- copy the rootfs (including kernel! - you have to build it explicitly)
- install the bootloader

to do so, you should have full exclusive access to the harddrive.
this may be accomplished by attaching (e.g. external usb case) the target HD to another linux PC
or by booting the PC with the HD using an existing live CD/pendrive (e.g. an old ubuntu CD lying around) or similar which has basic tools like fdisk (and if you want to encrypt a partition, with cryptsetup and luks support) available.

note that encryption of the root partition requires an initramfs with busybox and cryptsetup installed, and usage of the cryptdevice parameter (parameter on the kernel command line, which is passed to the initramfs)
https://wiki.archlinux.org/index.php/Dm-crypt/System_configuration#cryptdevice <br>
take a look at KEEP/squash-tool (mkinitramfs function) for how to create such an initramfs. <br>
related: [encrypted-filesystems](../wiki/encrypted-filesystems)

## Run-down for MBR installation
- use fdisk to create a 100 MB boot partition, followed by the root partition and optionally a swap partition and mark the boot partition as bootable
- format the boot partition with ext3 and mount it
- format the root partition with ext4 and mount it
- copy the contents of /boot from the sabotage rootfs to the boot mount
- copy the contents of the sabotage rootfs to the root mount (with cp -a to prevent symlinks)
- edit extlinux.conf on the boot mount and point the kernel to boot from the root partition (if done as described, usually /dev/sda2)
- unmount both mounts
- dd mbr.bin (ships with extlinux) to what is to become /dev/sda in the final sys (use with the same options as in utils/write-hd-image.sh)
- run extlinux -i on the partition that is to become the boot partition

## Run-down for (u)EFI (64bit) installation
Most systems use 64bit efi, exceptions are intel itanium and maybe some older apple hardware.
Syslinux efi can only be built on a 64bit x86_64 sabotage system.

- you need to install the `syslinux6` and `gptfdisk` package - the latter has the `gdisk` GPT partitioning program.
- build your kernel
- the disk needs to be partitioned as a GPT disk. the first partition on your hard disk needs to be a fat32 (vfat) partition - this usage is authorised by microsoft without a license. size should be around 256MB. the type needs to be "EFI system partition" with code `ef00`. you probably also want a swap partition that's 1-2x the size of your physical RAM (efi code: `8200`) and a root partition for your system (efi code `8300` works for any linux data partition).
- format the fat partition: `mkfs.vfat -F 32 /dev/sda1`
- in the fat partition, create a /EFI/BOOT directory
- copy the files menu.c32, libutil.c32, ldlinux.e64 and syslinux.efi from /lib/syslinux/efi64 to the /EFI/BOOT on the fat partition
- create the file syslinux.cfg on the fat partition, example contents for a boot menu would be
```
    UI menu.c32
    PROMPT 0
    TIMEOUT 100
    DEFAULT $config_name
    LABEL $config_name
          MENU LABEL $config_name
          KERNEL $your_kernel
          INITRD $your_initrd
          APPEND $your_boot_params
```
- you do not have to have an initrd, if you don't, just leave the line out of the config
- $your_boot_params should at least contain a correct boot= stanza
- $config_name can be anything.
- the block between LABEL and APPEND can be repeated any number of times, for alternate kernels, rootfs-es, options etc.
- create a file /EFI/BOOT/syslinux.cfg that contains just the line

```    INCLUDE /syslinux.cfg```

- this is just so one can boot MBR and efi syslinux with the same configuration, if you do not need this functionality, just put all the lines in /EFI/BOOT/syslinux.cfg without the include

- you will now need to run the command ```syslinux -i $dev``` where $dev is your installation's boot (vfat) partition's device identifier (e.g. /dev/sda1)

## making a GPT disk bootable in both BIOS and EFI computers

apart from doing the above steps for an (U)EFI installation, the following is necessary so a GPT-partitioned disk can also be booted by computers supporting only legacy BIOS boot.

combining the above with these instructions is probably the optimal setup as you can put the so-prepared disk into any
PC and it should boot just fine.

prerequisites: `syslinux6` and gdisk or sgdisk tool from `gptfdisk` package. note that if you don't need EFI, the instructions here work also with `syslinux6` built on an i386 host.

since EFI requires a FAT boot partition anyway, we will use that partition to install syslinux' MBR boot loader.
since MBR boot requires an active partition, we will use gdisk to set the required flag.

run `gdisk /dev/sda`, then type `x` for "extra functionality (experts only)", then `a` "set attributes", when asked pick the partition number which is probably 1, and when asked for which bit to enable, type `2` ("legacy BIOS bootable") and save your changes by typing `w`.

if you want to automate the steps, you can also use `sgdisk` from the same package like this: `sgdisk -A 1:set:2 /dev/sda` where 1 is the partition number.

now mount the partition and copy `ldlinux.sys` from `/lib/syslinux/bios/` to its root directory.
that's the main binary doing all the heavy lifting, for a direct boot to kernel without menu nothing else is required.

you can also optionally `cp -a /lib/syslinux/bios/*.c32 .` if you want to use any advanced features such as a boot menu. at least libutil.c32 needs to be in the root directory, but it's probably possible to use other "modules" such as menu.c32 using a pathname pointing to the EFI/BOOT directory. otoh these files are pretty tiny anyway, so having them twice shouldn't be a huge issue.

like in the EFI install above, you also need a `syslinux.cfg` in the root directory, use the above template or something minimal like this:

```
DEFAULT linux
LABEL linux
 SAY now booting linux
 KERNEL boot/vmlinuz
 APPEND rw root=/dev/sda3 initrd=boot/initrd.img rootwait mitigations=off
```

next we install a gpt-compatible boot sector to the protective MBR of the GPT disk:
`dd if=/lib/syslinux/bios/gptmbr.bin of=/dev/sda bs=440 count=1 conv=notrunc`

the last missing step is to run `extlinux -i /mnt/fatpart` **on the directory where the partition is still mounted**.
this writes the FAT partition boot sector with some required info to boot. `syslinux` could also be used, however its usage is more complicated and requires an external `mcopy` binary from the `mtools` package.
so just do it with extlinux.

useful links that helped figuring out the above:

https://wiki.archlinux.org/title/Syslinux

https://www.lightofdawn.org/blog/?viewDetailed=00024

## installation on USB media
when the kernel tries to open the rootfs, USB drivers may not be loaded yet.
thus you should add `rootwait` to the kernel command line, e.g. `root=/dev/sdb1 rootwait`