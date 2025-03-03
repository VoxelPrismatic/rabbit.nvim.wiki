# Description

The ![version shield][shield] Rabbit tracks all buffers that you have ever visited in the current directory, and orders them
similar to [zoxide](https://github.com/ajeetdsouza/zoxide). 

<br><br>

# Options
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
| `path_key` | `str` \| `func():str` | *nil* | Scope directory, [wiki][path_key] |

[path_key]: https://github.com/VoxelPrismatic/rabbit.nvim/wiki/Custom-Path-Key

<br><br>

# Preview
![image](https://github.com/VoxelPrismatic/rabbit.nvim/assets/45671764/c57520ae-a5fa-495d-8389-1f48f3169c63)

<br><br>

# Changelog
<ul>
  <li><details><summary><b>v5a</b></summary><ul>
    <li>No longer hangs when you open it immediately after starting neovim</li>
    <li>No longer lists directories</li>
    <li>Now saves properly after deleting, then quitting nvim</li>
  </ul></details></li>

  <li><details><summary><b>v5</b></summary><ul>
    <li>Fixed the <code>path_key</code> implementation</li>
    <li>Switched to tabs</li>
  </ul></details></li>

  <li><details><summary><b>v4a</b></summary><ul>
    <li>A few optimizations to take advantage of new features</li>
  </ul></details</li>

  <li><details><summary><b>v4</b></summary><ul>
    <li>

Added the `path_key` option, see [wiki][path_key] for details

</li>
  </ul></details</li>

  <li><details><summary><b>v3</b></summary><ul>
    <li>Added the <code>ignore_opened</code> option</li>
    <li>No longer redraws the entire window upon delete</li>
    <li>Switched storage to dir:file instead of file:dir <i>This will clear upon migration</i></li>
  </ul></details</li>

  <li><details><summary><b>v2</b></summary><ul>
    <li>Now separates by current working directory</li>
  </ul></details</li>

  <li><details><summary><b>v1</b></summary><ul>
    <li>Initial release</li>
  </ul></details</li>
</ul>





[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.oxide&label=Oxide&labelColor=white&color=yellow