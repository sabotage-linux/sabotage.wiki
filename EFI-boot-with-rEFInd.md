# rEFind efi bootmanger

- create gpt partitions with gdisk if not created already by following the instructions after the below command where /dev/nvme0n1 is the disk
```
    $ gdisk /dev/nvme0n1
```
- create a partion for efi by typing n of size about 256M and typing hex code ef00 to make the partition type EFI system partition

- create the root partition next by typing n in the prompt and typing hex code 8300 for Linux filesystem type

- now write the gpt partitions to the disk by typing w and following the prompts

- format the efi partition as fat32 like below where /dev/nvme0n1p5 is the efi partition
```
    $ mkfs.vfat /dev/nvme0n1p5
```
- format the root partition for example in ext4 and mount it. Lets call the mountpoint $ROOT

- mount the efi partition for e.g in $ROOT/boot
```
    $ mount /dev/nvme0n1p5 $ROOT/boot
```
- now after building stage1 chroot into it then install kernel
```
    $ butch install kernel
```
- now download refind from https://sourceforge.net/projects/refind/files/0.14.2/refind-bin-0.14.2.zip/download and unzip it and copy the refind_x64.efi binary
```
    $ unzip refind-bin-0.14.2.zip
    $ cd refind-bin-0.14.2/refind
    $ mkdir -p /boot/efi/refind
    $ cp refind_x64.efi /boot/efi/refind/
    $ touch /boot/efi/refind/refind.conf

```
- put like the following in refind.conf where /dev/nvme0n1p6 is the root device

```
    menuentry "Sabotage" {
            loader  /vmlinuz
            options "root=/dev/nvme0n1p6 rw"
    }
```

- now boot to efi boot menu and select the options
