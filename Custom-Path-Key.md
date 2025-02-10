# Path Keys
Rabbit allows you to create a custom `path_key` function should you choose to scope your workspace outside of the current directory. Eg, if you always want to parent to the git directory when working in a submodule.

By default, all plugins defer to the Rabbit path key function, which, by default, is `vim.fn.getcwd()`

### Where you can use path keys
Path keys can be set either globally (in Rabbit config) or per plugin, allowing you to, say, reopen previously closed buffers from the last session in your submodule, but harpoon will always scope to the parent git folder.

### How to set path keys
A `path_key` can be either a string, or a function that returns a string. This function will accept no arguments.

```lua
-- ~/.config/nvim/lua/rabbit.conf.lua

local git_cache = {}
local function git_path_key()
    -- This only works on unix-like environments. Sorry, Windows users
    require("rabbit").flags.path_debug = ""
    local path = vim.fn.getcwd()
    local res = git_cache[path]
    if res ~= nil then
        return res
    end

    local parts = {}
    for part in string.gmatch(path, "([^/]+)") do
        table.insert(parts, part)
    end

    while #parts > 0 do
        local git_path = "/"
        for _, part in ipairs(parts) do
            git_path = git_path .. part .. "/"
        end

        local find = io.popen("find " .. git_path .. ".git -maxdepth 0 -type d 2> /dev/null")
        if find == nil then
            error("Could not popen")
        end

        local lines = {}
        for line in find:lines() do
            lines[#lines + 1] = line
        end

        find:close()

        if #lines > 0 then
            git_cache[path] = git_path
            return git_path
        end

        table.remove(parts, #parts)
    end

    require("rabbit").flags.path_debug = "No git directory found"
    return path
end

local function plugin_path_key()
    -- whatever you like
    return vim.fn.getcwd()
end

return { ---@type LazyPluginSpec
    "voxelprismatic/rabbit.nvim",
    -- other stuff

    opts = { ---@type Rabbit.Options
         -- This disables scoping, meaning plugins, by default, will produce the same result regardless of where Neovim is opened
        path_key = "global path key",
        
        plugin_opts = {
            harpoon = {
                opts = {
                    path_key = git_path_key,
                },
            },
            reopen = {
                opts = {
                    path_key = plugin_path_key,
                },
            },
            oxide = {
                opts = {
                    -- Empty, meaning it will use the rabbit.opts.path_key function defined above
                },
            },
        },
    },
}
```

### Debugging
Internally, Rabbit calls `rabbit.path_key_fallback()`, which tests available path keys, and returns `vim.fn.getcwd()` 
if none are available. 

It also sets:
- `rabbit.flags.path_key`
  - Indicates which function was used
    - `"plugin:func"` - `path_key` function defined at the plugin level (like `git_path_key` above)
    - `"plugin:str"` - `path_key` static string defined at the plugin level
    - `"global:func"` - `path_key` function defined at the Rabbit level
    - `"global:str"` - `path_key` string defined at the Rabbit level, like (`"global path key"` above)
    - `"fallback"` - The default `vim.fn.getcwd()`
      - `fallback` is only ever used if the user-defined `path_key` functions/strings are not functions or strings. If your function returns the same value as `vim.fn.getcwd()`, it will still say `plugin:func` or `global:func`.
- `rabbit.flags.last_path`
  - Value returned from the last `rabbit.path_key_fallback()` call

When developing your own `path_key` function, you may also use the `path_debug` flag:
```lua
require("rabbit").flags.path_debug = "anything you like"
```

This is an example using the above git function:
| git: not found | git: found |
|-|-|
| ![image](https://github.com/user-attachments/assets/2359652c-9d79-4b2d-96cb-6b57fba77e6a) | ![image](https://github.com/user-attachments/assets/4115fc7a-d96c-48cb-bb11-8d032a805647) |

