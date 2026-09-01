# 💡 Tips

## MultiCursor
------------------

Vim does not have a native MultiCursor feature, but it provides equally powerful substitution techniques that cover the same use cases.

### MultiLine
------------------

Edit the same position across multiple lines at once:

1. Activate **Visual Block** (`Ctrl + V`) and select the lines you want
2. Press `Shift + I`
3. Type your edit, then press `Escape` (or save with `Ctrl + S`)

```vim
(<Ctrl>+V)(<Shift>+I)hello(<Esc>)
```

![multi_visua](images/multi_visua.gif)

---

### MultiWord
------------------

Replace multiple occurrences of a word one by one:

1. Search for the word — e.g. `/int`
2. Press `cgn` to change the match
3. Type your replacement, then press `Escape`
4. Press `.` to apply the same change to the next occurrence
5. Press `n` to skip an occurrence

```vim
/int<Enter>cgn float<Esc>..n.
```

![multiword](images/multiword.gif)

---

### Substitution
------------------

You can also select text and run a search/replace on it:

1. Activate **Visual Line** (`Shift + V`) or select with the mouse
2. Immediately press `:`
3. You'll see `:'<,'>s/` — add your pattern, e.g. `:'<,'>s/float/int`

![substrate](images/substrate.gif)

You can also use `Ctrl + F` and press `Tab` to switch to replace mode.  
`Space + R` is a shortcut that opens `Ctrl + F` in replace mode with the word under the cursor pre-filled.

![ctrlf](images/search_replace.png)

---

## Snippets
------------------

SupraVim ships with built-in snippets to speed up coding:

> `makefile_c` — Makefile for a C project  
> `makefile_cpp` — Makefile for a C++ project  
> `mainn` — C program skeleton, `main(int ac, char *av[])`  
> `mainv` — C program skeleton, `main(void)`  
> `mainh` — `main(int ac, char **av)` with the usual `#include`s  
> `loop` — for loop  
> `if` — if statement  
> `elif` — if/else statement  
> `while` — while loop  
> `ifndef` — ifndef guard  

---

## Auto-close brackets
------------------

SupraVim automatically closes brackets, quotes, and parentheses as you type.

![autoclose](images/autoclose.gif)

---

## Function info
------------------

Press **`Ctrl + Space`** to display documentation for the function under the cursor (shows doc comments above the function).

If the LSP misbehaves on a C project, try switching from ccls to clangd:

```bash
suprapack add clangd14
```

---

## Comment styles
------------------

SupraVim supports multiple comment styles — just prefix your comment accordingly.

![image](images/better_comment.png)

---

## Macros
------------------

Record a macro with `q` to replay a sequence of keystrokes.

![macro](images/macro.gif)

Example — a macro that wraps the word under the cursor with `std::cout <<` and `<< std::endl`:

![macro2](images/macro2.gif)

1. Press `q` followed by a letter to name the macro (e.g. `qp`)
2. Press `i` to enter insert mode
3. Type `std::cout <<`
4. Press `Escape` to return to normal mode
5. Press `a` to append after the cursor
6. Type `<< std::endl`
7. Press `Escape` to return to normal mode
8. Press `q` again to stop recording

Run the macro with `@p`. It will wrap whatever is under the cursor automatically.

---

### GitHub Copilot
------------------

**WARNING:** Learning to code with Copilot is a bad idea — it's a productivity tool for experienced developers, not a learning aid.

Install it via the SupraVim GUI (plugin section) or from the command line:

```bash
suprapack add plugin-github-copilot
```

Then follow the setup instructions inside Vim:

```vim
:Copilot setup
```

---

## Tags / Jump to definition
------------------

Press `Ctrl + Up` on any symbol to jump to its definition. `Ctrl + Down` jumps back.

`Ctrl + MouseClick` also works.

Supported for functions, structs, and defines.
