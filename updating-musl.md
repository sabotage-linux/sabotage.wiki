**automatic update:**

when the sabotage upstream repo (this one here) was updated, you can simply overwrite KEEP/ and pkg/ in your /src with the contents of the git repo (utils/update-chroot may be used to automate that)

then simply:

```sh
butch rebuild musl
```

**manual update:**

do your ./configure and make as usual, but as the last step:

```sh
make DESTDIR=/opt/musl install
```
