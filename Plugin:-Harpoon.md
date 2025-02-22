# Description

The ![version shield][shield] Rabbit is a basic listing that allows you to set up a workspace. You can add and remove buffers (not marks), similar to [ThePrimeagen/Harpoon][harpoon2]. 

> [!NOTE]
> This is simply emulating functionality, and has absolutely nothing to do with Prime's plugin whatsoever.

## Creating collections
You can create collections of files, eg frequently accessed files in a submodule. By default, you can hit `A` to create a group

## Renaming collections
When inside a collection, try to delete the first entry (`#up!`). It will prompt you to rename the collection.

## Moving collections
Like other plugins, you can delete a file or collection, then add it again to move it. 
Simply go to the parent collection, delete, and add it again. You can even move it in other collections. 
Keep in mind that you can only have one reference to that collection at a time. That, of course, means that you can't
add a collection to itself, either.

*When copying/moving a collection, Rabbit will automatically add `+`s to avoid conflicts with existing collections*

## Deleting collections
Simply hit the delete key while hovering over the collection you want to delete.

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
| ignore_opened | bool | false | If true, this will not list buffers currently open |
| path_key | str <br>\| *fun*()<b>-&gt;</b>str | *nil* | Scoped directory, [wiki][path_key] |
| conflict_parent | "copy" <br>\| "move" <br>\| "prompt" | "prompt" | Default action when you try to move a collection into itself |
| conflict_copy | "copy" <br>\| "move" <br>\| "prompt" | "prompt" | Default action when you try to move an existing collection |

[path_key]: https://github.com/VoxelPrismatic/rabbit.nvim/wiki/Custom-Path-Key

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
    <summary><code>harpoon.func.<b>file_add</b>(<i>line</i>)</code></summary>

Adds the current (or last deleted) file at the current cursor position

<ul><li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| line | integer | Current line number (not bounded) |

</details></li></ul>

<br/><br/>
</details>

<details>
    <summary><code>harpoon.func.<b>file_del</b>(<i>line</i>)</code></summary>


Deletes the file at the current cursor position. <br/>
Also sets the deleted entry as "current file" so you can move it around.

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| line | integer | Current line number (not bounded)

</details></li>

  <li><details><summary><b>Notes</b></summary>

1. You should double-check when deleting files, as there is a recursive listing which allows the user to create collections. 
   - Validate your location with `harpoon.listing.paths` and `harpoon.listing.recursive`
2. Attempt to delete any entries starting with `rabbitmsg://#up!` will ask the user to rename the collection.


</details></li></ul>

<br/><br/>

</details>

<details>
    <summary><code>harpoon.func.<b>group</b>(<i>line</i>)</code></summary>

Creates a new collection at the current cursor position. Also asks the user for the collection name.<br/>
*If you delete a collection, fear not! `file_del` and `file_add` manages this too.


<ul><li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| line | integer | Current line number (not bounded) |

</details></li></ul>

<br/><br/>
</details>

<details>
    <summary><code>harpoon.func.<b>group_up</b>()</code></summary>

Moves to the parent collection, if applicable.<br/>
*Use `#harpoon.listing.paths > 0` to check if harpoon is in a collection*

<br/><br/>
</details>

<details>
    <summary><code>harpoon.func.<b>select</b>(<i>line</i>)</code></summary>

Selects the current entry. It will open the collection or file.

<ul><li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| line | integer | Current line number (not bounded) |

</details></li></ul>

<br/><br/>
</details>

<br/><br/>

# Changelog
<ul>
  <li><details><summary><b>v5</b></summary><ul>
    <li>
      No longer crashes when you accidentally delete the <code>#up!</code> entry
        <ul><li>Falls back to "something went terribly wrong here"</li></ul>
    </li>
    <li>You can no longer delete the <code>#up!</code> entry</li>
    <li>Attempt to delete the <code>#up!</code> entry will ask for you to rename the group</li>
    <li>You can no longer put a collection inside itself</li>
    <li>
      You can only have one reference to a collection at a time
      <ul><li>Rabbit will prompt you when a conflict is found</li></ul>
    </li>
    <li>Copying/moving two collections with the same name to the same spot will add <code>+</code>s to avoid conflicts</li>
    <li>Uses the new Menu and Warn APIs</li>
    <li>Default actions for conflicts to bypass the menu</li>
  </ul></details></li>

  <li><details><summary><b>v4</b></summary><ul>
    <li>Fixed the <code>path_key</code> implementation</li>
    <li>Switched to tabs</li>
  </ul></details></li>

  <li><details><summary><b>v3b</b></summary><ul>
    <li>Action keys (1-9) now work properly when selecting a collection</li>
  </ul></details></li>

  <li><details><summary><b>v3a</b></summary><ul>
      <li>A few optimizations to take advantage of new Rabbit features</li>
      <li>Fixed a bug where switching the <code>path_key</code>'s output would break</li>
  </ul></details></li>

  <li><details><summary><b>v3</b></summary><ul>
    <li>Fixed a bug where switching the cwd would attempt to follow the path of the previous cwd and break</li>
    <li>

Added a `path_key` option, see [wiki][path_key] for details

</li>
  </ul></details></li>

  <li><details><summary><b>v2</b></summary><ul>
    <li>Now supports collections, so you can make folders inside of harpoon for subprojects</li>
  </ul></details></li>

  <li><details><summary><b>v1a</b></summary><ul>
    <li>
      Fixed a bug where you could duplicate entries out of bounds<br>
      <i>I had the right code, just in the wrong spot 🤦</i>
    </li>
  </ul></details></li>

  <li><details><summary><b>v1</b></summary><ul>
    <li>Initial release</li>
  </ul></details></li>
</ul>

[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.harpoon&label=Harpoon&labelColor=white&color=yellow
[harpoon2]: https://github.com/theprimeagen/harpoon/tree/harpoon2