# Vim

Here is the Epiconf vim configuration

## Plugins

Epiconf use few plugins in vim:
- [`vim-airline`](https://github.com/vim-airline/vim-airline) → Beautiful status bar
- [`nerdtree`](https://github.com/preservim/nerdtree) → File tree explorer
- [`syntastic`](https://github.com/vim-syntastic/syntastic) → Syntax checking
- [`completor`](https://github.com/maralla/completor.vim) → Auto completor
- [`indentline`](https://github.com/Yggdroot/indentLine) → Indentation mark
- [`vim-move`](github.com/matze/vim-move) → For move lines with good indentation

## Shortcuts

### Normal shortcuts

Here is the list of normal mode shortcuts:
- `Ctrl+x` : Save and quit (with clang format)
- `Ctrl+q` : Quit without saving
- `<` : Change tab to left
- `>` : Change tab to right
- `+` : Add new tab
- `Ctrl+f` : Clang format the file
- `Ctrl+t` : Toggle the tree
- `Ctrl+l` : Deactivate highlighting

### Insert Mode

- `Ctrl+x` : Save and quit (with clang format)
- `Ctrl+q` : Quit without saving
- `Ctrl+s` : Save file
- `Ctrl+z` : Undo
- `Ctrl+y` : Redo
- `Ctrl+v` : Paste
- `Ctrl+f` : Clang format the file

### Visual Mode

- `Ctrl+c` : Copy
- `Ctrl+v` : Paste
- `Backspace` : Delete (with copy)
- `cc` : Copy in default clipboard

## Snippets

Epiconf add multiples snippets (in normal mode):
- `@for` → `for` syntax
- `@jfor` → `for` syntax with `j`
- `@kfor` → `for` syntax with `k`
- `@while` → `while` syntax
- `@if` → `if` syntax
- `@elif` → `else if` syntax
- `@else` → `else` syntax
- `@marg` → `main` function
- `@main` → `main` with no arguments
- `@std` → classics includes
- `@pd` → `printf` syntax
- `@struct` → `struct` syntax
- `@dbp` → `main` with `printf` 