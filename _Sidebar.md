# How to filter directories

By default, the `live filter` don't filter the directory names but it's so painful if you have many folders in your project.

## The setting

To filter the directory names, you just put this code to your init.lua.

```lua
require("nvim-tree").setup {
  live_filter = {
    prefix = "[FILTER]: ",
    always_show_folders = false,
  }
}
```
