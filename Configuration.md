The `setup` function provided by Tundra can overwrite default settings. Settings
are overwritten by passing a table into the `setup` function. Settings that
aren't specified inside this table default to their respective base
configuration setting.

## Example configuration

The creator of Tundra recommends the following configuration as a starting point:

```lua
require('nvim-tundra').setup({
  transparent_background = false,
  dim_inactive_windows = {
    enabled = false,
    color = nil,
  },
  editor = {
    search = {},
    substitute = {},
  },
  syntax = {
    booleans = { bold = true, italic = true },
    comments = { bold = true, italic = true },
    conditionals = {},
    constants = { bold = true },
    fields = {},
    functions = {},
    keywords = {},
    loops = {},
    numbers = { bold = true },
    operators = { bold = true },
    punctuation = {},
    strings = {},
    types = { italic = true },
  },
  diagnostics = {
    errors = {},
    warnings = {},
    information = {},
    hints = {},
  },
  plugins = {
    lsp = true,
    treesitter = true,
    nvimtree = true,
    cmp = true,
    context = true,
    dbui = true,
    gitsigns = true,
    telescope = true,
  },
  overwrite = {
    colors = {},
    highlights = {},
  },
})

vim.opt.background = 'dark'
vim.cmd('colorscheme tundra')
```

> You can omit empty tables (and `nil` fields) if you don't want to customise
> that field in the `setup` function. Omitted fields default to their respective
> base configuration setting.

The `setup` function is a prerequisite to the `colorscheme` command to respect
any overwritten settings. The [Settings](Settings) section of this wiki
provides additional information for each setting in the `setup` function.
