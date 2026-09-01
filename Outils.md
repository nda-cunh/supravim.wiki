# 🔧 Tools

## Debugger (GDB)
---------------

Debugging is launched with **Ctrl + F5**, from normal or insert mode. It runs on
**C**, **C++** and **Vala** buffers — on anything else SupraVim just asks what you
expect it to debug.

Make sure to compile your program with the `-g` or `-g3` flag to get full debug information.

SupraVim closes SupraTree and starts `Termdebug`. When the project has **no
Makefile**, it debugs `./a.out` directly. When there **is** a Makefile it cannot
guess the binary name, so GDB starts without a program — point it at yours with:

```
file path/to/your/executable
```

You can also exit debug mode with **Ctrl + Q**, just like the terminal.

**Quick summary:**

1. Compile with `-g`
2. Press `Ctrl + F5` to launch the debugger
3. Run `file path/to/your/executable` (e.g. `file ../a.out`)
4. That's it — happy debugging!

![image](images/gdb.png)

---

## Terminal
---------------

SupraVim gives you several ways to open a shell:

| Shortcut | Terminal |
|----------|----------|
| **Ctrl + T** | Horizontal split, 15 rows |
| **Space + t + t** | SupraTerm — a floating popup terminal |
| **Space + t + h** | Horizontal split |
| **Space + t + v** | Vertical split |

### Using it

To scroll through history, switch to normal mode (**Escape**). To type again, switch back to insert mode (**i**).

**Ctrl + Q** closes the terminal (it sends `exit` to the shell).

> In the **SupraTerm** popup, **Escape** and **Ctrl + Q** both close the popup right
> away — there is no normal mode to fall back to.

### Shortcuts inside the terminal

| Key | Sends |
|-----|-------|
| **F5** / **F6** / **F7** | `supramake run` / `run2` / `run3` |
| **Shift + Arrow** | Move to the neighbouring window |
| **Escape** | Back to normal mode (to scroll, copy, …) |

These are literal keystrokes typed into the shell, so they run the `run`, `run2`
and `run3` rules of the project you are standing in.

> Outside the terminal, **F5**, **F6** and **F7** are SupraMake *slots* and run
> whatever you assigned them — see **[SupraMake](SupraMake)**.

![image](images/terminal.png)

---
