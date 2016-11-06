A Freedesktop.org-compliant applications menu.

Usage
-----

Just call `build` with no arguments to feed the `items` variable in your main `awful.menu` with your system applications. Example:

```lua
mymainmenu = awful.menu.new({ items = freedesktop.menu.build() })
```