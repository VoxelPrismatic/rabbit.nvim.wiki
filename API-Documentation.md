```lua
local rabbit = require("rabbit")
```
# Basic interface
### Opening Rabbit
```lua
---@param mode string Plugin name
rabbit.Window(mode)
```
1. Checks if Rabbit is already open
   - If true, it will close and return
2. Create a [new buffer]
3. [Redraw] window contents
4. Move cursor if necessary

### Switching modes
```lua
---@param mode string Plugin name
---@return Rabbit.Instance For chaining, eg for selections
rabbit.Switch(mode)
```
1. Closes Rabbit
2. Calls [`rabbit.Window(mode)`](#opening-rabbit)

