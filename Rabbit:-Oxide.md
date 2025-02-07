## Description

The ![version shield][shield] Rabbit tracks all buffers that you have ever visited in the current directory, and orders them
similar to [zoxide](https://github.com/ajeetdsouza/zoxide). 


### Options
```lua
require("rabbit").setup({                   ---@type Rabbit.Options
    plugin_opts = { oxide = { opts = {      ---@type Rabbit.Plugin.Oxide.Options
        ignore_opened = false,
    }}},
})
```
| field | type | default | description |
|-|-|-|-|
| `maxage` | `integer` | 1000 | Like Zoxide's aging algorithm |
| `ignore_opened` | `boolean` | true | Do not list currently open buffers |
| `path_key` | `function()` -> `string` | `require("rabbit").opts.path_key` | Scope directory (eg for git root) |

# Preview
![image](https://github.com/VoxelPrismatic/rabbit.nvim/assets/45671764/c57520ae-a5fa-495d-8389-1f48f3169c63)


# Changelog
### v4
- Added `path_key` which will allow you to scope the cwd to the git root folder (or anything else)
### v3
- Added `ignore_opened` option
- No longer redraws the entire window upon delete
- Switched storage to dir:file instead of file:dir

### v2
- Separates by current working directory

### v1
- Initial verson




[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.oxide&label=Oxide&labelColor=white&color=yellow