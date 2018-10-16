A Freedesktop.org-compliant applications menu.

# Awesome 4.x branch

Usage
-----

```lua
mymainmenu = freedesktop.menu.build() -- this is an awful.menu
```

### Input table

Variable | Meaning | Type | Default
--- | --- | --- | ---
`icon_size` | Icons size | int | 16
`before` | Entries to put before the retrieved ones | table | empty table
`after` | Entries to put after the retrieved ones | table | empty table
`skip_items` | [Entries not to be retrieved](https://github.com/lcpz/awesome-freedesktop/pull/3) | table | empty table
`sub_menu` | [Set the generated menu in its own entry](https://github.com/lcpz/awesome-freedesktop/pull/10) | string or false | false

## Examples

### Freedesktop entries only

```lua
mymainmenu = freedesktop.menu.build()
```

![Freedesktop entries only](https://linx.li/selif/8gxtrgxq.png)

### Integrated with default `rc.lua`

```lua
myawesomemenu = {
    { "hotkeys", function() return false, hotkeys_popup.show_help end },
    { "manual", terminal .. " -e man awesome" },
    { "edit config", string.format("%s -e %s %s", terminal, editor, awesome.conffile) },
    { "restart", awesome.restart },
    { "quit", function() awesome.quit() end }
}
mymainmenu = freedesktop.menu.build({
    before = {
        { "Awesome", myawesomemenu, beautiful.awesome_icon },
        -- other triads can be put here
    },
    after = {
        { "Open terminal", terminal },
        -- other triads can be put here
    }
})
```

![Integrated in default rc.lua](https://linx.li/selif/inllul7k.png)

# Awesome 3.5.x branch

Usage
-----

Just call `build` with no arguments to feed the `items` variable in your main `awful.menu` with your system applications. Examples:

```lua
-- freedesktop entries only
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