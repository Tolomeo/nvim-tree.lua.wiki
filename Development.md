# Getting Started

[Fork](https://github.com/nvim-tree/nvim-tree.lua/fork) this repo and read through [CONTRIBUTING.md](https://github.com/nvim-tree/nvim-tree.lua/blob/master/CONTRIBUTING.md)

# Clean Room

It is strongly advised to develop in a "clean room" using the minimal configuration, so that your plugins and other customisations don't interfere with nvim-tree.

See [bug report](https://github.com/nvim-tree/nvim-tree.lua/issues/new?assignees=&labels=bug&template=bug_report.yml) for some background on the minimal configuration.

```sh
cp .github/ISSUE_TEMPLATE/nvt-min.lua /tmp
```

Change

```lua
      "nvim-tree/nvim-tree.lua",
```

to your fork e.g.

```lua
      "~/src/nvim-tree.lua.myfork",
```

Run with

```sh
nvim -nu /tmp/nvt-min.lua
```

# Debug Logging

Using `print` can be a little problematic when there are many messages.

See `:help nvim-tree.log`

Enable dev type:
```lua
    log = {
      enable = true,
      truncate = true,
      types = {
        all = false,
        config = false,
        copy_paste = false,
        dev = true,
        diagnostics = false,
        git = false,
        profile = false,
        watcher = false,
      },
    },
```

Require the logger:
```lua
local log = require "nvim-tree.log"
```

Add string.format style log lines e.g.:
```lua
log.line("dev", "do_copy uid %d '%s' -> '%s'", source_stats.uid, source, destination)
```

Watch:
```sh
tail -F ~/.cache/nvim/nvim-tree.log
```

# Re-running setup

Setup may be run many times by the user and you are encouraged to test it.

```lua
:lua _G.setup()
```

