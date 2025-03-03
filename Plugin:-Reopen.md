# Description

The ![version shield][shield] Rabbit tracks all buffers that the current window has closed, and orders them in order of most recent close.
This does separate by window, although I should probably add a "global" option.

Also, when opening a new instance of neovim, Rabbit will ask you if you want to recover any of the files you closed with.

<br><br>

# Options
| name | type | default | description |
|-|-|-|-|
| `path_key` | `str` \| `func():str` | *nil* | Scoped directory, [wiki][path_key] |

[path_key]: https://github.com/VoxelPrismatic/rabbit.nvim/wiki/Custom-Path-Key

<br><br>

# Change Log
<ul>
  <li><details><summary><b>v5</b></summary><ul>
    <li>Fixed hang when opening without any previous buffers being closed</li>
    <li>Removes directories from the listing</li>
    <li>You can now delete entries</li>
  </ul></details></li>

  <li><details><summary><b>v4</b></summary><ul>
    <li>Fixed the <code>path_key</code> implementation</li>
    <li>Switched to tabs</li>
  </ul></details></li>

  <li><details><summary><b>v3a</b></summary><ul>
    <li>A few optimizations to take advantage of new features</li>
  </ul></details</li>

  <li><details><summary><b>v3</b></summary><ul>
    <li>

Added the `path_key` option, see the [wiki][path_key] for more details

</li>
  </ul></details</li>

  <li><details><summary><b>v2</b></summary><ul>
    <li>A few optimizations to take advantage of new features</li>
  </ul></details</li>

  <li><details><summary><b>v1</b></summary><ul>
    <li>Initial Release</li>
  </ul></details</li>
</ul>

[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.reopen&label=Reopen&labelColor=white&color=yellow