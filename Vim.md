# Vim

Here is the Epiconf vim configuration

## Plugins

Epiconf use few plugins in vim:
- [`vim-airline`](https://github.com/vim-airline/vim-airline) → Beautiful status bar
- [`nerdtree`](https://github.com/preservim/nerdtree) → File tree explorer
- [`syntastic`](https://github.com/vim-syntastic/syntastic) → Syntax checking
- [`completor`](https://github.com/maralla/completor.vim) → Auto completor
- [`ultisnips`](https://github.com/SirVer/ultisnips) → For snippets
- [`vim-snippets`](https://github.com/honza/vim-snippets) → For snippets
- [`indentline`](https://github.com/Yggdroot/indentLine) → Indentation mark
- [`vim-move`](github.com/matze/vim-move) → For move lines with good indentation
- [`vim-clang-format`](https://github.com/rhysd/vim-clang-format) → For clang format
- [`vim-game-snake`](https://github.com/johngrib/vim-game-snake) → Snake in vim
- [`game_engine.vim`](https://github.com/rbtnn/game_engine.vim) → Vim game engine
- [`mario.vim`](github.com/rbtnn/vim-mario) → To play Mario
- [`cmake4vim`](http://github.com/ilyachur/cmake4vim) → CMake plugin

## Shortcuts

### Normal Mode

Here is the list of normal mode shortcuts:
- `Ctrl+x` : Save and quit (with clang format)
- `Ctrl+s` : Save
- `Ctrl+q` : Quit without saving
- `<` : Change tab to left
- `>` : Change tab to right
- `+` : Add new tab
- `Ctrl+f` : Clang format the file
- `Ctrl+t` : Toggle the tree
- `Ctrl+l` : Deactivate highlighting
- `Ctrl+z` : Undo (when `VSCODE` variable is activate)
- `Ctrl+u` : Move vim on background (when `VSCODE` variable is activate)
- `<F5>` : Try to compile actual file
- `Ctrl+d` : Go to definition
- `<F9>` : Reset and reload CMake
- `<F10>` : Select CMake target
- `<F11>` : Build and run with CMake

### Insert Mode

- `Ctrl+x` : Save and quit (with clang format)
- `Ctrl+q` : Quit without saving
- `Ctrl+s` : Save file
- `Ctrl+z` : Undo
- `Ctrl+y` : Redo
- `Ctrl+v` : Paste the default clipboard
- `Ctrl+f` : Clang format the file
- `Ctrl+r` : Move vim in background
- `<F5>` : Try to compile actual file
- `Tab` : Next completor selection
- `Shift+Tab` : Previous completor selection
- `Enter` : Validate completor selection
- `Ctrl+d` : Go to definition

### Visual Mode

- `Ctrl+c` : Copy default clipboard
- `Ctrl+v` : Paste default clipboard
- `Ctrl+x` : Copy and delete in default clipboard
- `Backspace` : Delete (with copy)

## Snippets

Epiconf add multiples snippets (in normal mode):
- `@for` → `for` syntax
- `@jfor` → `for` syntax with `j`
- `@kfor` → `for` syntax with `k`
- `@while` → `while` syntax
- `@if` → `if` syntax
- `@elif` → `else if` syntax
- `@else` → `else` syntax
- `@switch` → `switch` syntax
- `@case` → `case` syntax (with `break`)
- `@marg` → `main` function
- `@main` → `main` with no arguments
- `@std` → classics includes
- `@pd` → `printf` syntax
- `@struct` → `struct` syntax
- `@dbp` → `main` with `printf` 
- `@com` → Add comment separator
- `@fcom` → Add doxygen comment
- `@prag` → `pragma once` synthax 