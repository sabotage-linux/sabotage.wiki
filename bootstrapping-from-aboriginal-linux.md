bootstrapping from aboriginal is a little more tricky because it uses uclibc, which in turn lacks posix_spawn(), required by butch.

- use prebuilt system images together with the corresponding cross-compiler published on aboriginal DL site.
- create image file at least 8GB (ext3)
- place sabotage git and all tarballs there (using a loop mount)
- put /opt/landley-cross-compiler/bin into PATH first
- start qemu using ./dev-environment.sh (if it successfully finds the crosscompiler, it will display a message about successful distcc)


you have 2 options to bootstrap butch:

a) use a musl/glibc crosscompiler (i.e. from GregorR/musl-cross) for your target and build a static butch binary

b)
- download musl 0.8.9 (because it uses the old musl-gcc wrapper which works with landleys toolchain)
- build musl manually into a home prefix on a r/w mounted imagefile
- use "musl-gcc -static" to build butch

then put BUTCH_BIN=path/to/butch.binary into your stage0 config.

from here on, you can continue as usual.

build times usgin QEmu / armv6l on a 3.1 Ghz 8core machine:

    2012.10.06 01:58:41 building stage0_gcc3 (/home/sabotage.bld/src/build/build_stage0_gcc3.sh) -> /home/sabotage.bld/src/logs/build_stage0_gcc3.log
    2012.10.06 02:21:07 building stage0_musl (/home/sabotage.bld/src/build/build_stage0_musl.sh) -> /home/sabotage.bld/src/logs/build_stage0_musl.log
    2012.10.06 02:37:02 building stage0_mini-kernel-headers (/home/sabotage.bld/src/build/build_stage0_mini-kernel-headers.sh) -> /home/sabotage.bld/src/logs/build_stage0_mini-kernel-headers.log
    2012.10.06 02:37:02 building stage0_butch (/home/sabotage.bld/src/build/build_stage0_butch.sh) -> /home/sabotage.bld/src/logs/build_stage0_butch.log
    2012.10.06 02:37:09 building stage0_patch (/home/sabotage.bld/src/build/build_stage0_patch.sh) -> /home/sabotage.bld/src/logs/build_stage0_patch.log
    2012.10.06 02:41:23 building stage0_busybox (/home/sabotage.bld/src/build/build_stage0_busybox.sh) -> /home/sabotage.bld/src/logs/build_stage0_busybox.log
    2012.10.06 03:01:08 building stage0_binutils (/home/sabotage.bld/src/build/build_stage0_binutils.sh) -> /home/sabotage.bld/src/logs/build_stage0_binutils.log
    2012.10.06 04:06:33 building stage0_make (/home/sabotage.bld/src/build/build_stage0_make.sh) -> /home/sabotage.bld/src/logs/build_stage0_make.log
    2012.10.06 04:09:20 building stage0_finish (/home/sabotage.bld/src/build/build_stage0_finish.sh) -> /home/sabotage.bld/src/logs/build_stage0_finish.log
    2012.10.06 04:09:22 done.

2.5 hours for stage0.

i would recommend you to save $R once you have your stage0, to save time in case you need multiple rebuilds.