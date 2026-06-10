# SupraProjects

---

## 📦 Suprapack — The SupraVim Package Manager

Suprapack is the package manager for SupraVim.  
It allows you to install programs, plugins, and tools **directly in your HOME directory** — no root access required.

### Install a package

Use **add** or **install**:

```bash
suprapack install <package1> <package2> <...>
# Example:
suprapack install lua vala-language-server
```

![Suprapack Install Example](images/suprapack.png)

---

### Uninstall a package

Use **remove** or **uninstall**:

```bash
suprapack uninstall <package1> <package2> <...>
```

---

### Other useful commands

| Commande | Description |
|----------|-------------|
| `suprapack list` | List installed packages |
| `suprapack search <name>` | Search for a package |
| `suprapack update` | Update the package list |
| `suprapack list_files <name>` | List files installed by a package |
| `suprapack info <name>` | Show information about a package |

---

## 🛠 Supramake — Project Compilation in SupraVim

**supramake** is a powerful command used by SupraVim to compile your projects easily, with support for multiple build systems and intelligent autodetection.

### Default keybindings in SupraVim

- **F5** → `supramake run`
- **F6** → `supramake run2`
- **F7** → `supramake run3`
- **<space>+F5** → Open FuzzyMake to list and select build rules/targets to execute interactively

### Supported build systems and autodetection

Supramake supports:

- **Makefile**  
- **meson.build**  
- **CMakeLists.txt** (CMake)  
- **build.ninja** (Ninja)  

For projects **without a build system**, supramake can autodetect source files in languages such as C, C++, Vala, Python, Rust, and Bash, and provides default `run` and `run2` targets to build and execute your programs.

### How supramake works

If your project contains a recognized build system, supramake will automatically find it regardless of your current directory in the project and execute the specified rule or target.

For example, pressing **F5** will run the `run` target or rule.

You can also manually run any rule or target:

```vim
:Make clean
```

### Using Supramake outside of SupraVim

You can also use Supramake from your shell (alias `smake` available):

Example Makefile:

```makefile
NAME=hello

all:
    gcc main.c -o $(NAME)

run: all
    ./$(NAME)
```

Supramake works like `make`, but it **automatically finds the nearest Makefile** and runs the given rule, no matter your current directory in the project.  
This solves the common issue where `make rule` fails outside the Makefile directory.

### Passing arguments to your program

Add the `$(ARGS)` variable in your Makefile:

```makefile
all:
    echo Hello $(ARGS)
```

Run with arguments:

```bash
supramake run -- <args>
```

From SupraVim, you can set arguments with:

```vim
:SetArgv 5 4 3 2 1
```

Or via the shell:

```bash
export ARGS="5 4 3 2 1"
smake
```

---

### Supported build systems

**Supported project build files:**

- Makefile
- meson.build

**Supported languages without a build file:**

- C
- C++
- Vala
- Python
- Rust
- Bash

---

## 🐻 Suprabear — Fast compile_commands.json Generator

Suprabear is a lightning-fast generator for `compile_commands.json` files, essential for language servers and code analysis tools.

### What is **compile_commands.json** ?

This file provides detailed information about how each translation unit (source file) in a project is compiled. It includes compiler flags, include paths, and macros, allowing tools like language servers (LSPs) and code analyzers to accurately parse and understand your codebase.

### Features

- **autobear**: automatic generation of **compile_commands.json**  
- Supports fast and accurate detection of the project root  
- Much faster than compiledb and bear  

### Enable or disable autobear

You can easily toggle the `autobear` feature in SupraVim:

```bash
supravim --enable autobear
supravim --disable autobear
```

---

## 📏 SupraNorm — Norminette Plugin

SupraNorm is a code style checker for 42 school projects.

- Disable permanently:

```bash
supravim --disable norme
```

- Install via:

```bash
suprapack install plugin-norminette
```

- Temporarily disable for the current session with **Space + F3**.

---
## 🤖 Suprabrain (AI Chat for SupraVim)

Suprabrain is an AI assistant for SupraVim.  
Ask it for help, and it can:

- Provide information about SupraVim  
- Install programs or plugins  
- Change your theme  
- Enable or disable options  
- Answer your questions  

To install:

```bash
suprapack install suprabrain
```

![Suprabrain Example](images/suprabrain.png)

---

## 🎮 Discord Rich Presence

SupraVim peut afficher ton activité sur Discord en temps réel (fichier ouvert, langage, etc.).

Cette fonctionnalité est optionnelle et compilée conditionnellement (`-DDISCORD_PRESENCE`).
Elle est gérée par le **supravim-server** qui tourne en arrière-plan quand Vim est ouvert.

---
