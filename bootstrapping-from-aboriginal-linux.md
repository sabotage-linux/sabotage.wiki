- download musl 0.8.9 (because it uses the old musl-gcc wrapper which works with landleys toolchain)

- build musl manually into a home prefix on a r/w mounted imagefile

- use "musl-gcc -static" to build butch or stage0 (preferably only butch, needs some tweaks to build-butch.sh so that it doesnt try to rebuild butch but rather uses your binary)


this is necessary to build butch, because it uses posix_spawn which is not available on uclibc.


from here on, you can continue as usual.
