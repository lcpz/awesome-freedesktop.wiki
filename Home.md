Welcome to the Awesome-Freedesktop wiki!

Installation
---------------

### Arch Linux

[AUR package](https://aur.archlinux.org/packages/awesome-freedesktop-git/)

### Other distributions

```shell
git clone https://github.com/copycat-killer/awesome-freedesktop.git ~/.config/awesome/freedesktop
```

Also available via [LuaRocks](https://luarocks.org/modules/copycat-killer/awesome-freedesktop).

Usage
--------

First, include it into your `rc.lua`:

```lua
local freedesktop = require("freedesktop")
```

Then check out the submodules you want:

- [Menu](https://github.com/copycat-killer/awesome-freedesktop/wiki/Menu)
- [Desktop icons](https://github.com/copycat-killer/awesome-freedesktop/wiki/Desktop)