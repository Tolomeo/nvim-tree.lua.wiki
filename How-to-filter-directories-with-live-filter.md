By default, the `live filter` doesn't filter the directory names but it's so painful if you have many folders in your project.

## The setting

you just put this code to your init.lua.

```lua
require("nvim-tree").setup {
  live_filter = {
    prefix = "[FILTER]: ",
    always_show_folders = false, -- Turn into false from true by default
  }
}
```
