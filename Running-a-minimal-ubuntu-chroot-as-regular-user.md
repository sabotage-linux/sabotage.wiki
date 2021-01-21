sometimes it's convenient to run a specific piece of software that's either only available for ubuntu (or glibc), or building it would require to build a huge clusterfuck of dependencies. here's how you can use ubuntu inside your sabotage install (and as regular user at that).

- prepate a directory in your home:

```
    $ mkdir ~/ubuntu
    $ cd ~/ubuntu
```

- get a minimal ubuntu rootfs

```
    $ wget http://cdimage.ubuntu.com/ubuntu-base/releases/20.04.1/release/ubuntu-base-20.04.1-base-amd64.tar.gz
    $ mkdir root
    $ cd root
    $ tar xf ubuntu-base-20.04.1-base-amd64.tar.gz
```

if your tar is from GNU coreutils, use instead:

```
    $ tar --same-owner -xf ubuntu-base-20.04.1-base-amd64.tar.gz
```
this prevents issues with file ownership when you extract it as root.

- make sure you have correct permissions for all files inside root/:

```
    $ chown -R username:username root/
```
where username is your username.

- edit inside root/ the file /etc/passwd and remove the last line containing the user _apt:

```
    $ nano root/etc/passwd
```

- fill inside root/ the file /etc/resolv.conf with a nameserver ip

```
    $ echo "nameserver 8.8.8.8" > root/etc/resolv.conf
```

- copy from sabotage git dir the file enter-chroot to your ~/ubuntu dir:

```
    $ wget https://raw.githubusercontent.com/sabotage-linux/sabotage/563d56edea4077ff30425716eb624e562bdfedb9/enter-chroot
    $ chmod +x enter-chroot
```

- replace the line `/bin/sh --login` with `/bin/bash --login` in enter-chroot

- get super-chroot (it's like a 20 line version of bubblewrap)

```
    $ mkdir KEEP ; cd KEEP
    $ wget https://raw.githubusercontent.com/sabotage-linux/sabotage/4d436870d2173ebc05c1ab1f7e8e4ec7693bffb0/KEEP/super_chroot.c
    $ cd ..
```

- remove the 3 lines containing the string "tarballs" in KEEP/super_chroot.c

- put the following lines inside a file called `config`:

```
export SABOTAGE_BUILDDIR="$HOME/ubuntu/root"
export SUPER=1
[ -z "$H" ] && H="$PWD"
export K="$H"/KEEP
export R="$SABOTAGE_BUILDDIR"
```

now you can use `./enter-chroot` to chroot into the ubuntu rootfs as regular user. the first thing you want to do is run `apt update` and then install some tools your need inside the chroot.

good luck!