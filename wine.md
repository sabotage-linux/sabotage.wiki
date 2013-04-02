wine builds fine on sabotage i386

in order to use it on x86_64, one needs to use packages built on i386 sabotage.

the following 32bit packages are required in order to succesfully run simple delphi programs:
````
wine
musl
````

and:

32bit-packages.txt:
````
alsa-lib #if sound needs to be supported
freetype
libpng
libsm
libx11
libxau
libxcb
libxext
libxi
libxrender
ncurses
zlib-dynamic
````
you can get them off /opt from a sabotage i386 image or rootfs.

from musl, we need libc.so, everything from the wine package and lib/*.so* from all other packages.

make a directory to put the stuff, i use /32bit here.

````sh
mkdir -p /32bit/lib
mv musl-i386/lib/libc.so /32bit/lib
ln -sf /32bit/lib/libc.so /lib/ld-musl-i386.so.1
echo "/32bit/lib:/32bit/wine/lib" > /etc/ld-musl-i386.path
cd /32bit
tar xf wine.i386.tar.xz
for p in `cat 32bit-packages.txt` ; do
  tar xf "$p".i386.tar.xz
  mv "$p"/lib/* lib/
  rm -rf lib/pkgconfig
done
rm lib/*.a
````
now it should be possible to use /32bit/wine/bin/wine to execute windblows programs.

here's a pre-made package that includes what has been done in the above steps

http://mirror.wzff.de/sabotage/bin/wine-i386-bundle.tar.xz

sha512sum: 
2475ac72f62a7d611ab1ca14a6a58428bd07339f81e384bf1bbbd0187b2467c371f79fee9d028149eebd3c6a80999e5676364d1bc8054022f89de8cc66169b84

you only need to create the ld-musl-i386.so symlink and the entry in /etc/ld-musl-i386.path