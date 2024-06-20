## Description

The ![version shield][shield] Rabbit is a basic listing that allows you to set up a workspace. You can add and remove buffers (not marks), similar to
[ThePrimeagen/Harpoon][harpoon2]. Please note that this is simpily emulating functionality, and has absolutely nothing to do with Prime's plugin whatsoever.



## Migrate
If you want to use similar keybinds, along the lines of `ui.nav_file(n)`, you can set up the following:
```lua
function rabbit_select(n)
    require("rabbit").Switch("harpoon")
    require("rabbit").func.select(n)
end

vim.keymap.set("n", "<C-h>", function() rabbit_select(1) end)
vim.keymap.set("n", "<C-t>", function() rabbit_select(2) end)
vim.keymap.set("n", "<C-n>", function() rabbit_select(3) end)
vim.keymap.set("n", "<C-s>", function() rabbit_select(4) end)
```



## Options
```lua
require("rabbit").setup({                   ---@type Rabbit.Options
    plugin_opts = { harpoon = { opts = {    ---@type Rabbit.Plugin.Harpoon.Options
        ignore_opened = false,
    }}},
})
```
| field | type | default | description |
|-|-|-|-|
| `ignore_opened` | bool | false | If true, this will not list buffers currently open |



## Changelog
### v2
- Now supports collections, so you can make folders inside of harpoon for subprojects
### v1.1
- Fixed a bug where you could duplicate entries out of bounds \
  *I had the right code, just in the wrong spot 🤦*
### v1
- Initial release

[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.harpoon&label=Harpoon&labelColor=white&color=yellow
[harpoon2]: https://github.com/theprimeagen/harpoon/tree/harpoon2