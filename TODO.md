# TODO

##  kernel:
* XEN - needs some research

* <del>aufs</del> not considered important anymore

* <del>security patches</del> kernel is regularly updated

* <del>grsecurity</del> done

* <del>crypto</del> done

* <del>alsa</del> done

##  userland:
* <del>dmcrypt</del> done

* NOTE: (from bitshark) :  Recommend considering the use of Qt4 / Qt5 libraries for X11 Desktop env rather than GTK2 with a million dependencies.  The bloat is much lower for QT5, and the apps are much faster than QT4.   Furthermore, with LXQT out now and getting more popular, there is a DE that is native QT.  There are also many lightweight browsers based on QT5. http://qt-apps.org/  Just a thought in any case.

* <del>a lightweight, but well working desktop browser.</del> currently lynx, dillo, netsurf, midori, and firefox are available. netsurf seems to have the best potential for a small but usable browser, but there's still work to be done.

* <del>xchat</del> done, via own ixchat (fork of xchat)

* <del>abiword</del>

* brasero: current brasero seems to depend on a lot of gnome bloat: dbus, gconf, gvds, ... maybe we can find an older version that has more reasonable requirements and works with GTK+2. having to run dbus or a gconf daemon is verboten.

* gparted : not really crucial but could be helpful for new users.

* <del>openal</del> done

* <del>alsa utils</del> done

* <del>libsdl</del> done

* <del>major SSL certificates (they seem to come with firefox on suse) for git etc
  (otherwise HTTPS connection will be refused) </del> done

* <del>usable X11 environment with openbox/lxde</del> done

* <del>check http://git.alpinelinux.org/cgit/aports/tree/main/gcc/APKBUILD PIE-patches and SSP related stuff for gcc</del> we have SSP support now, however there are a couple issues. making the toolchain PIE by default gives a bit more security, but has a performance and size impact, so we will not do it for now.

* <del>userspace PAX stuff http://git.zx2c4.com/exheres/commit/?id=53edd1c867918427bf640c600e3f0becc4ea70e1</del> done