# Neovim

Epiconf add neovim config

## Plugins

Here is the plugin list:
- [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) → For lsp config
- [mason.nvim](https://github.com/mason-org/mason.nvim) → For download new lsp
- [bufferline.nvim](https://github.com/akinsho/bufferline.nvim) → Pretty buffer line
- [conform.nvim](https://github.com/stevearc/conform.nvim) → Code formatter
- [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim) → Show git modifications
- [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim) → Show indentations
- [mini.indentscope](github.com/echasnovski/mini.indentscope) → Show current indentations
- [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) → Pretty status bar
- [noice.nvim](https://github.com/folke/noice.nvim) → Pretty commandline bar
- [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) → Auto-completor
- [nvim-tree.lua](https://github.com/nvim-tree/nvim-tree.lua) → File tree
- [smartcolumn.nvim](https://github.com/m4xshen/smartcolumn.nvim) → Hide color column when line has less than 80 char
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) → Use fzf
- [tokyonight.nvim](https://github.com/folke/tokyonight.nvim) → Nvim theme
- [nvim-treesitter](github.com/nvim-treesitter/nvim-treesitter) → Parser
- [trouble.nvim](https://github.com/folke/trouble.nvim) → Show lsp error and warnings

## Shortcuts

### Normal Mode

General shortcuts:
- `Ctrl+x` : Save and quit (with clang format)
- `Crtl+q` : Quit without saving
- `Crtl+s` : Save
- `Ctrl+v` : Paste
- `Ctrl+l` : Open Lazy
- `Ctrl+n` : Open Mason
- `Alt+Left` : Go to left tab
- `Alt+Right` : Go to right tab
- `Ctrl+w` : Close tab
- `Alt+Up` : Go to left buffer
- `Alt+Down` : Go to right buffer
- `Ctrl+Shift+Enter` : Open terminal in vim
- `Ctrl+Enter` : Switch to opened terminal
- `Alt+i` : Completion menu
- `Ctrl+t` : Toggle tree

Lsp shortcuts:
- `gd` : Go to definition
- `gD` : Go to declaration
- `gb` : Go back
- `gs` : Show lsp signature help
- `<Space>rn` : Smart rename
- `gR` : Show lsp reference
- `gi` : Show lsp implementation
- `gt` : Show lsp type
- `<Space>D` : Show buffer diagnostic

Telescope shortcuts:
- `<Space>ff` : Search in filenames
- `<Space>fg` : Search in files
- `<Space>fb` : Search in buffer names
- `<Space>fx` : Search under cursor 

Trouble shortcuts:
- `<Space>xx` : Show diagnostic
- `<Space>xX` : Show buffered diagnostic
- `<Space>cs` : Show symbols
- `<Space>cl` : Show lsp definition and references
- `<Space>xL` : Show location list
- `<Space>xQ` : Show quickfix list

### Insert Mode

General shortcuts:
- `Ctrl+x` : Save and quit (with clang format)
- `Crtl+q` : Quit without saving
- `Crtl+s` : Save
- `Ctrl+z` : Undo
- `Ctrl+y` : Redo
- `Ctrl+v` : Paste

Completion shortcuts:
- `Shift-Tab` : Previous item
- `Tab` : Next item
- `Esc` : Abort
- `Enter` : Confirm

### Visual Mode

General shortcuts:
- `Ctrl+c` : Copy
- `Ctrl+v` : Paste