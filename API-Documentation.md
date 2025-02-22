[Rabbit.Instance]: https://github.com/VoxelPrismatic/rabbit.nvim/blob/master/lua/rabbit/luadoc/init.lua#L12
[Rabbit.Screen.Spec]: https://github.com/VoxelPrismatic/rabbit.nvim/blob/master/lua/rabbit/luadoc/screen.lua#L15

> [!NOTE]
> All typing information is in the [luadoc](/voxelprismatic/rabbit.nvim/tree/main/lua/rabbit/luadoc) folder

# Rabbit API
```lua
---@type Rabbit.Instance
local rabbit = require("rabbit")
```

## Basic Interface
<details><summary><code>rabbit.<b>Window</b>(<i>plugin</i>)</code></summary>

Closes Rabbit if it's open. Opens Rabbit if it's closed.

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| plugin | string | Plugin name |

</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>Switch</b>(<i>plugin</i>)</code></summary>

Always opens Rabbit to a particular plugin

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| plugin | string | Plugin name |

</details></li>

  <li><details><summary><b>Returns</b></summary>

| idx | type | description |
|-|-|-|
| - | [Rabbit.Instance][Rabbit.Instance] | For chaining |

Example of chaining:
```lua
-- Opens the plugin and immediately selects the first entry
require("rabbit").Switch(...).func.select(1)
```

</details></li>
</ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>Redraw</b>()</code></summary>

Actually draws contents to the screen

<br/><br/>
</details>

<br><br>

## Drawing Routine
<details>
  <summary><code>rabbit.<b>ShowMessage</b>(<i>text</i>)</code></summary>

Clears screen, displays text, and handles wrapping

<ul><li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| text | string | Message to display |

</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>RelPath</b>(<i>source</i>, <i>target</i>)</code></summary>

Generates a relative path object for highlighting

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| source | string | Origin file (where *from*) |
| target | string | Destination file (where *to*) |

</details></li>

  <li><details><summary><b>Returns</b></summary>

| key | type | description |
|-|-|-|
| dir | string | Directory portion; automatically shortened to fit on screen |
| name | string | File name portion; unchanged |

</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>Legend</b>(<i>plugin</i>, <i>line</i>)</code></summary>

Sets keybinds and draws keymap legend for quick reference

<ul><li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| plugin | string? | Plugin name |
| line | integer? | Which line to start drawing on |

</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>MakeBuf</b>(<i>plugin</i>)</code></summary>

Creates the buffer and stores context for drawing. Also calls the `RabbitEnter` event.

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| plugin | string | Plugin name |

</details></li>

  <li><details><summary><b>Returns</b></summary>

<table>
  <tr><th>key</th><th>type</th><th>description</th></tr>
  <tr><td>nr</td><td>integer</td><td>Buffer ID</td></tr>
  <tr><td>w</td><td>integer</td><td>Calculated window width</td></tr>
  <tr><td>h</td><td>integer</td><td>Calculated window height</td></tr>
  <tr><td rowspan="2">fs</td><td><code>false</code></td><td>Rabbit is windowed</td></tr>
  <tr><td><a href="https://github.com/VoxelPrismatic/rabbit.nvim/blob/master/lua/rabbit/luadoc/screen.lua#L15">Rabbit.Screen.Spec</a></td><td>Empty line</td></tr>
  <tr><td>pos</td><td>integer</td><td>Column the cursor should land on</td></tr>
</table>

</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>BufHighlight</b>()</code></summary>

Simply highlights the cursor's current line, if the position is a valid selection

<br/><br/>
</details>

<br><br>

## Plugins & Setup
<details>
  <summary><code>rabbit.<b>setup</b>(<i>opts</i>)</code></summary>

Sets up configuration and loads selected plugins

<ul><li><details><summary><b>Parameters</b></summary>
<table>
  <tr><th>param</th><th>type</th><th>description</th></tr>
  <tr><td rowspan="2">opts</td><td><a href="https://github.com/VoxelPrismatic/rabbit.nvim?tab=readme-ov-file#rabbitoptions">Rabbit.Options</td><td>Options</td></tr>
  <tr><td>string</td><td>Keybind to open rabbit</td></tr>
</table>
</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>attach</b>(<i>plugin</i>, <i>default</i>)</code></summary>

Attaches a plugin to Rabbit. 

> **NOTICE**
> 1. Plugins should never share a name
> 2. Plugins should never bind an autocmd

<ul><li><details><summary><b>Parameters</b></summary>
<table>
  <tr><th>param</th><th>type</th><th>description</th></tr>
  <tr><td rowspan="2">plugin</td><td>string</td><td>Built-in plugin name<br><i>(harpoon, oxide, reopen, history)</i></td></tr>
  <tr><td><a href="https://github.com/VoxelPrismatic/rabbit.nvim/wiki/Custom-Plugin#rabbit-plugin-spec">Rabbit.Plugin</a></td><td>Custom plugin</td></tr>
  <tr><td>default</td><td>boolean?</td><td>If true, this will be the new default plugin (the one that's opened first)</td></tr>
</table>
</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>rabbit.<b>make_mem</b>(<i>name</i>)</code></summary>

Creates a persistent memory file and returns the filepath

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| name | string | File name, generally the plugin name |

</details></li>

  <li><details><summary><b>Returns</b></summary>

| idx | type | description |
|-|-|-|
| - | string | The real file path |

</details></li></ul>

<br/><br/>
</details>

<details>
    <summary>rabbit.func<b>[...]</b></summary>

Each plugin has its own implementation of these functions. The only default ones are the following:
- rabbit.func.**select**(ln)
  - Selects the current entry
- rabbit.func.**close**()
  - Closes the Rabbit window
> **Parameters:**<br/>
> `ln`: integer - The current line number (not bounded)

**IMPORTANT:** Double-check the plugin-specific API documentation, as it may override the default functionality.
For example, `harpoon.func.select(...)` will check if the current entry is a collection. If not, it will revert to the default `rabbit.func.select(...)`

<br/><br/>
</details>

<br><br>

## Event Propagation
<details>
  <summary>rabbit.<b>autocmd</b>(...)</summary>

```lua
rabbit.autocmd(evt)
```
Propagates an event to all plugins
> **Parameters**<br/>
> `evt`: NvimEvent - The event to propagate

<br/><br/>
</details>

<details>
  <summary>rabbit.<b>ensure_listing</b>(...)</summary>

```lua
rabbit.ensure_listing(winid)
```
Creates an associated listing for a particular window in all plugins, so
the plugin doesn't have to do it manually.
> **Parameters**<br/>
> `winid`: integer - Window ID

<br/><br/>
</details>

<details>
  <summary>rabbit.<b>path_key</b>(...)</summary>

```lua
rabbit.path_key(plugin)
```
Returns the [path key](https://github.com/VoxelPrismatic/rabbit.nvim/wiki/Custom-Path-Key) that the plugin will use.
> **Parameters**<br>
> `plugin`: Rabbit.Plugin? - The target plugin. If `nil`, it will fallback to `rabbit.ctx.plugin`
>
> **Returns**<br>
> `string` - The filepath

<br><br>
</details>

<br><br>

<hr>

<br><br>

# Input API
```lua
local input = require("rabbit.input")
```
## Free input
<details>
  <summary>input.<b>prompt</b>(...)</summary>

```lua
input.prompt(title, callback, check)
```
Provides a textbox input
> **Parameters**<br/>
> `title`: string - The question/prompt input<br/>
> `callback`: fun(str) - Callback for when the input is accepted. The parameter is the input string<br/>
> `check`: *?* fun(str): bool - Check function to verify input. Returns `false` on invalid input

<br/><br/>
</details>

## Choices
<details>
  <summary>input.<b>menu</b>(...)</summary>

```lua
input.menu(title, description, default, finally, entries)
```
Creates a menu in which the user can select from multiple options

to be completed

<br><br>
</details>
<br><br>

<hr>

<br><br>

# Set API
```lua
local set = require("rabbit.plugins.util")
```
## Set/Array
<details>
  <summary>set.<b>index</b>(...)</summary>

```lua
set.index(t, e)
```
Finds the first index of an entry in the table
> **Parameters**<br/>
> `t`: table\<int, E\> - The "array" of elements<br/>
> `e`: E - The element to locate
>
> **Returns**<br/>
> `integer` - The index of the entry
> `nil` - When the entry was not found

<br/><br/>
</details>

<details>
  <summary>set.<b>sub</b>(...)</summary>

```lua
set.sub(t, e)
```
Removes all instances of an entry in the table
> **Parameters**<br/>
> `t`: table\<int, E\> - The "array" of elements<br/>
> `e`: E - The element to remove
>
> **Returns**<br/>
> `boolean` - Whether or not anything was removed

<br/><br/>
</details>

<details>
  <summary>set.<b>add</b>(...)</summary>

```lua
set.add(t, e)
```
Removes all instances of an entry in the table, and adds a new one
as the first element
> **Parameters**<br/>
> `t`: table\<int, E\> - The "array" of elements<br/>
> `e`: E - The element to add

<br/><br/>
</details>

<br><br>

## Files & Memory
<details>
  <summary><code>set.<b>read</b>(<i>name</i>)</code></summary>

Reads a JSON file and returns the table; returns an empty table if the file doesn't exist

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| name | string | The file name to load |

</details></li>

  <li><details><summary><b>Returns</b></summary>

| idx | type | description |
|-|-|-|
| - | table | The parsed JSON object |

</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>set.<b>save</b>(<i>name</i>, <i>tbl</i>)</code></summary>

Saves a table to a file as JSON

<ul>
  <li><details><summary><b>Parameters</b></summary>

| param | type | description |
|-|-|-|
| name | string | File name to write to |
| tbl | table | The table to save as JSON |

</details></li>

  <li><details><summary><b>Returns</b></summary>

| idx | type | description |
|-|-|-|
| - | boolean | Whether or not the save was successful |

</details></li></ul>

<br/><br/>
</details>

<details>
  <summary><code>set.<b>clean</b>(<i>tbl</i>, <i>only_children</i>)</code></summary>

Cleans a listing table to remove any deleted files & folders

<ul>
  <li><details><summary><b>Parameters</b></summary>
<table>
  <tr><th>param</th><th>type</th><th>description</th></tr>
  <tr><td rowspan="2">tbl</td><td>{ [int] : str }</td><td>An array of file names</td></tr>
  <tr><td>{ [str] : any }</td><td>A dictionary of { [filename] : any } objects</td></tr>
  <tr><td>only_children</td><td>boolean?</td><td>If true, the first set of keys will NOT be touched. Useful for custom path_key functions</td></tr>
</table>
</details></li>

  <li><details><summary><b>Returns</b></summary>

| idx | type | description |
|-|-|-|
| - | table | The cleaned up table |

</details></li></ul>

<br/><br/>
</details>

<br><br><hr><br><br>

# Internal flags
| scope | flag | type | description |
|-|-|-|-|
| Rabbit | `path_key` | str | These are set from the last `RabbitEnter` event<br><table><tr><th>value</th><th>description</th></tr><tr><td><code>unset</code></td><td>Rabbit has not been called yet</td></tr><tr><td><code>plugin:func</code></td><td>Custom path key <b>function</b> set at the plugin level</td></tr><tr><td><code>plugin:str</code></td><td>Custom path key <b>string</b> set at the plugin level</td></tr><tr><td><code>global:func</code></td><td>Custom path key <b>function</b> set at the global (Rabbit) level</td></tr><tr><td><code>global:str</code></td><td>Custom path key <b>string</b> set at the global (Rabbit) level</td></tr><tr><td><code>fallback</code></td><td>No custom path key function has been set</td></tr></table> |
| Rabbit | `last_path` | str | The path value from the last `RabbitEnter` event |
| Rabbit | `path_debug` | str | For developer use only. Rabbit will never touch this. It will be printed underneath, [like so](https://github.com/VoxelPrismatic/rabbit.nvim/wiki/Custom-Path-Key#debugging) |
| Plugin.sys | `path_key` | bool | If set, then this plugin uses a custom `path_key` function or string.<br>Use with the set.clean function: <code>set.clean(tbl, p.flags.sys.path_key)</code><br><br>*note: this is only set upon plugin initialization |

