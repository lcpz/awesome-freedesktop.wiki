Freedesktop.org-compliant basic desktop icon functionalities.

```lua
freedesktop.desktop.add_icons(args)
```

Usage
-----

First, define an `icon_theme` variable string in your `theme.lua`, for instance:

```lua
theme.icon_theme = "Adwaita"
```

Then, add the following to your `rc.lua`:

```lua
for s = 1, screen.count() do
    freedesktop.desktop.add_icons({screen = s})
end
```

the input argument is a table which can contain the following variables, all optional:

Variable | Meaning | Type | Default
--- | --- | --- | ---
`screen` | Screen where to show icons | int | `mouse.screen`
`dir` | Directory to lookup | string | "~/Desktop"
`showlabels` | Define whether to show labels or not | booblean | true
`open_with` | Define file manager to use | string | "xdg_open"
`baseicons` | Base icons to show | table | see [default base icons](https://github.com/copycat-killer/awesome-freedesktop/wiki/Desktop#base-icons)
`iconsize` | Icons size  | table | see [default icons size](https://github.com/copycat-killer/awesome-freedesktop/wiki/Desktop#icons-size)
`labelsize` | Labels size | table | see [default labels size](https://github.com/copycat-killer/awesome-freedesktop/wiki/Desktop#labels-size)
`margin` | Margin between icons | table | see [default margin size](https://github.com/copycat-killer/awesome-freedesktop/wiki/Desktop#margin)

Default tables
--------------

### Base icons

```lua
baseicons = {
    [1] = {
        label = "This PC",
        icon  = "computer",
        onclick = "computer://"
    },
    [2] = {
       label = "Home",
       icon  = "user-home",
       onclick = os.getenv("HOME")
    },
    [3] = {
       label = "Trash",
       icon  = "user-trash",
       onclick = "trash://"
    }
}
```

You can redefine `baseicons` using the same style (index array), in order to preserve the entries order.

For every entry, `label` is the label, `icon` is the icon name (alternatively, you can use an absolute path), and `onclick` is the argument for `args.open_with`. All three are strings.

### Icons size

```lua
iconsize = { width = 48, height = 48 }
```

### Labels size

```lua
labelsize = { width = 140, height = 20 }
```

### Margin

```lua
margin = { x = 20, y = 20 }
```