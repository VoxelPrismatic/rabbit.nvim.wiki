## Description

The ![version shield][shield] Rabbit tracks all buffers that the current window has visited, and orders them in order of most recent visit.
Again, this separates by window, so even in split screen, Rabbit will not conflate the two histories.

Also, when opening a new window, Rabbit will ask if you want to recover the history of the last window closed, just in case if you closed it mistakenly.

## Options
```lua
require("rabbit").setup({                   ---@type Rabbit.Options
    plugin_opts = { history = { opts = {    ---@type Rabbit.Plugin.History.Options
        ignore_unlisted = true,
    }}},
})
```
| field | type | default | description |
|-|-|-|-|
| `ignore_unlisted` | bool | true | If true, this will not list unlisted buffers, like those from [Oil.nvim][oil] |

## Preview

https://github.com/VoxelPrismatic/rabbit.nvim/assets/45671764/9980a416-8a39-4405-82d9-e3af9afe39ff


## Changelog
### v3
- A few optimizations to take advantage of new features
### v2
- You can now recover the history of the most recently closed window
- Added the `ignore_unlisted` option
### v1
- Initial release


[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.history&label=History&labelColor=white&color=yellow
[oil]: https://github.com/stevearc/oil.nvim