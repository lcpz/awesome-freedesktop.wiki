A Freedesktop.org-compliant applications menu.

Usage
-----

Just call `build` with no arguments to feed the `items` variable in your main `awful.menu` with your system applications. Examples:

```lua
-- simple
mymainmenu = awful.menu({ items = freedesktop.menu.build() })
```

```lua
-- integrated in default rc.lua definition
myawesomemenu = {
    { "hotkeys", function() return false, hotkeys_popup.show_help end },
    { "manual", terminal .. " -e man awesome" },
    { "edit config", string.format("%s -e %s %s", terminal, editor, awesome.conffile) },
    { "restart", awesome.restart },
    { "quit", function() awesome.quit() end }
}
mymainmenu = awful.menu({
    items = {
        { "awesome", myawesomemenu, beautiful.awesome_icon },
        { "applications", freedesktop.menu.build() },
        { "open terminal", terminal },
    }
})
```