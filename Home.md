Welcome to the Awesome-Freedesktop wiki!

Installation
---------------

### Arch Linux

[AUR package](https://aur.archlinux.org/packages/awesome-freedesktop-git/)

### Other distributions

```shell
git clone https://github.com/lcpz/awesome-freedesktop.git ~/.config/awesome/freedesktop
```

Also available via [LuaRocks](https://luarocks.org/modules/lcpz/awesome-freedesktop):

```shell
luarocks install lcpz/awesome-freedesktop
```

Usage
--------

First, include it into your `rc.lua`:

```lua
local freedesktop = require("freedesktop")
```

Then check out the submodules you want:

- [Desktop icons](https://github.com/lcpz/awesome-freedesktop/wiki/Desktop)
- [Menu](https://github.com/lcpz/awesome-freedesktop/wiki/Menu)