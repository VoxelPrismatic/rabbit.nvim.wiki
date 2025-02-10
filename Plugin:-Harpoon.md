# Description

The ![version shield][shield] Rabbit is a basic listing that allows you to set up a workspace. You can add and remove buffers (not marks), similar to
[ThePrimeagen/Harpoon][harpoon2]. 

> [!NOTE]
> This is simply emulating functionality, and has absolutely nothing to do with Prime's plugin whatsoever.

<br/><br/>

# Migrate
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

<br/><br/>

# Options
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
| `path_key` | `function()` -> `string` | `require("rabbit").opts.path_key` | Scope directory (eg for git root) |

<br/><br/>

# API
```lua
-- Grabbing the raw plugin instance like this is NOT recommended
local harpoon = require("rabbit").plugins.harpoon

-- This is the recommended way since it also opens the Rabbit window
-- Any variables that need to be set will be set
local harpoon = require("rabbit").Switch("harpoon")
```

<details>
    <summary>harpoon.func.<b>file_add</b>(...)</summary>

```lua
harpoon.func.file_add(ln)
```
Adds the current (or last deleted) file at the current cursor position
> **Parameters**<br/>
> `ln`: integer - Current line number (not bounded)

<br/><br/>
</details>

<details>
    <summary>harpoon.func.<b>file_del</b>(...)</summary>


```lua
harpoon.func.file_del(ln)
```
Deletes the file at the current cursor position. <br/>
Also sets the deleted entry as "current file" so you can move it around.
> **Parameters**<br/>
> `ln`: integer - Current line number (not bounded)

<br/><br/>
</details>

<details>
    <summary>harpoon.func.<b>group</b>(...)</summary>

```lua
harpoon.func.group(ln)
```
Creates a new collection at the current cursor position. Also asks the user for the collection name.<br/>
*If you delete a collection, fear not! `file_del` and `file_add` manages this too.
> **Parameters**<br/>
> `ln`: integer - Current line number (not bounded)

<br/><br/>
</details>

<details>
    <summary>harpoon.func.<b>group_up</b>()</summary>

```lua
harpoon.func.group_up()
```
Moves to the parent collection, if applicable.<br/>
*Use `#harpoon.listing.paths > 0` to check if harpoon is in a collection*

<br/><br/>
</details>

<details>
    <summary>harpoon.func.<b>select</b>(...)</summary>

```lua
harpoon.func.select(ln)
```
Selects the current entry. It will open the collection or file.
> **Parameters**<br/>
> `ln`: integer - Current line number (not bounded)

<br/><br/>
</details>

<br/><br/>

<details>
  <summary>
    <h1>Changelog</h1>
  </summary>
  <ul>
    <li><details><summary><b>v3b</b></summary>
      <ul><li>Action keys (1-9) now work properly when selecting a collection</li></ul>
    </details></li>
    <li><details><summary><b>v3a</b></summary>
      <ul>
        <li>A few optimizations to take advantage of new Rabbit features</li>
        <li>Fixed a bug where switching the <code>path_key</code>'s output would break</li>
      </ul>
    </details></li>
    <li><details><summary><b>v3</b></summary>
      <ul>
        <li>Fixed a bug where switching the cwd would attempt to follow the path of the previous cwd and break</li>
        <li>Added a <code>path_key</code> option, which will allow you to scope the cwd to anything you like (eg git root)</li>
      </ul>
    </details></li>
    <li><details><summary><b>v2</b></summary>
      <ul><li>Now supports collections, so you can make folders inside of harpoon for subprojects</li></ul>
    </details></li>
    <li><details><summary><b>v1a</b></summary>
      <ul><li>
        Fixed a bug where you could duplicate entries out of bounds<br>
        <i>I had the right code, just in the wrong spot 🤦</i>
      </li></ul>
    </details></li>
    <li><details><summary><b>v1</b></summary>
      <ul><li>Initial release</li></ul>
    </details></li>
  </ul>
</details>

[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.harpoon&label=Harpoon&labelColor=white&color=yellow
[harpoon2]: https://github.com/theprimeagen/harpoon/tree/harpoon2