Currently the recipes for `awesome` are located [here](https://github.com/robotanarchy/sabotage/tree/awesome-wm). A pull request will be made once these are considered good enough.

### Installation
`butch install awesome`

### Get a working theme
The multicolor theme from [awesome-copycats](https://github.com/copycat-killer/awesome-copycats) works (probably the other themes from there, too). You'll only need to patch `~/.config/awesome/lain/widgets/yawn/init.lua`,
hardcode `local language` to `en_US`:
```lua
local language            = "en_US" -- string.match(os.getenv("LANG"), "(%S*$*)[.]") or "en_US" -- if LANG is not set
```