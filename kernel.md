the kernel is not built by default

to build it for i386 and x86_64, use

```sh
butch install kernel
```
that will build a hardened kernel with grsecurity applied

```sh
DISABLE_GRSEC=1 butch install kernel
```
will build a standard kernel without grsec

the sabotage images i distribute are built with both kernels.
basically i do the following:

```sh
butch install kernel
mv /boot/vmlinux /boot/vmlinux-grsec
mv /boot/System.map /boot/System.map-grsec
nano /boot/extlinux.conf
# copy paste the sabotage section and modify it to vmlinuz-grsec and sabotage-grsec as section name
DISABLE_GRSEC=1 butch install kernel
```

on non-x86 devices, the "kernel" package will only build the kernel headers, since the default config
will most likely *not* work on your device anyway.
most ARM boards need a ton of device specific patches.

