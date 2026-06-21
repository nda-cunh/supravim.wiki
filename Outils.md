# 🔧 Tools

## Debugger (GDB)
---------------

Debugging is launched with **Ctrl + F5**.

Make sure to compile your program with the `-g` or `-g3` flag to get full debug information.

If your program is launched through a Makefile, Vim may not locate the binary automatically — point GDB to it with:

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

Open with: **Shift + T**

To scroll through history, switch to normal mode (**Escape**). To type again, switch back to insert mode (**i**).

**Ctrl + Q** or the command **q** to close the terminal.

The **run**, **run2**, and **run3** rules from your Makefile can be triggered directly with **F5**, **F6**, **F7**.

![image](images/terminal.png)

---
