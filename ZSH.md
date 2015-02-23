### Installation
* `butch install zsh`
* Set as default shell in `/etc/passwd` and add this to your `/src/config`:

```
# make must not use /bin/zsh, it will break builds!
export SHELL=/bin/sh
```