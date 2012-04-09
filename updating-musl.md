due to the way the toolchain is built, you can't just recompile musl and install it.


you can either just compile musl locally and copy libc.a/so into /opt/toolchain


or make a backup copy of the musl-gcc wrapper and make install DESTDIR=/opt/toolchain

and then copy your backup over the newly created musl-gcc binary.


in case you installed musl and forgot to set DESTDIR, change /bin/musl-gcc so that 
it references "rawcc" instead of gcc, and remove the -lgcc_eh occurence
it's also advised to install it again into DESTDIR so that the toolchain has the same files

the symptoms of failing to do is a that musl-gcc calls itself recursively until it runs out of resources.
in the best case you will get a "fork error", in the worst your entire session will be terminated and you will get "ejected"