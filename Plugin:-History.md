# Description

The ![version shield][shield] Rabbit tracks all buffers that the current window has visited, and orders them in order of most recent visit.
Again, this separates by window, so even in split screen, Rabbit will not conflate the two histories.

Also, when opening a new window, Rabbit will ask if you want to recover the history of the last window closed, just in case if you closed it mistakenly.

<br><br>

# Options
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

<br><br>

# Preview

https://github.com/VoxelPrismatic/rabbit.nvim/assets/45671764/9980a416-8a39-4405-82d9-e3af9afe39ff

<br><br>

# Changelog
<ul>
  <li><details><summary><b>v3</b></summary><ul>
    <li>A few optimizations to take advantage of new features</li>
  </ul></details</li>

  <li><details><summary><b>v2</b></summary><ul>
    <li>You can now recover the history of the most recently closed window</li>
    <li>Added the <code>ignore_unlisted</code> option</li>
  </ul></details</li>

  <li><details><summary><b>v1</b></summary><ul>
    <li>Initial Release</li>
  </ul></details</li>
</ul>

[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.history&label=History&labelColor=white&color=yellow
[oil]: https://github.com/stevearc/oil.nvim