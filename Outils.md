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

## SupraSearch

ctrl + F

simple search and replace like VSCode.

![suprasearch](images/suprasearch.gif)


## FuzzySearch
---------------

FuzzySearch is a powerful tool for navigating and searching through your files, buffers, and Vim commands — drastically improving productivity with fast, fuzzy-matched results.

---

### Search for an occurrence across all files (grep)

Space + g

![image](images/FuzzyGrep.png)

---

### Search for a file in the project

Space + f

> Ctrl + S — open selected file in a horizontal split  
> Ctrl + V — open selected file in a vertical split  
> Ctrl + T — open selected file in a new tab

![image](images/fuzzyFile.png)

---

### Search clipboard history

Space + c

![fuzzyclip](images/fuzzyclip.png)

---

### Search open buffers

Space + b  
or  
Space + Space

---

### Run a build target (supramake)

Space + F5

FuzzyMake lets you pick and execute any rule or target exposed by supramake — from a Makefile, meson.build, etc.

![image](images/fuzzyMake.png)
