Image files are available at http://mirror.wzff.de/sabotage/

http://mirror.wzff.de/sabotage/sabotage-0.9.2-x86_64_5e7eda8.img.xz

sha512 442aa4d8fca1516e8ede95265eb62ef8cb9a78f674ae466c312b244c94179eb481d484911d52a8856d70f8026bac9048395c3a89237d9ce6cded4be93abab48e

unpack using xzcat (extracts to a 10GB imagefile)

launch using qemu-system-x86_64 imagefile

or alternatively convert to virtualbox format using 

    VBoxManage convertfromraw $IMG $VDI

if you use virtual box, you may have to change /bin/X to use different device ids (currently commented out)

you can also loopmount the image and copy the rootfs from there:
```
modprobe loop
losetup -f # find free loop device
losetup /dev/loop0 image.img
partprobe /dev/loop0
mount /dev/loop0p1 /mnt/img_boot
mount /dev/loop0p2 /mnt/img_root
cp -a /mnt/img_root extracted_root
cp -a /mnt/img_boot/* extracted_root/boot/
```


there's also a rootfs for armv7l available. kernel is not included, because the kernel has to be carefully adopted for each specific device its intended to run on.