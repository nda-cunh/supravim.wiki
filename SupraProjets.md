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

| Command | Description |
|---------|-------------|
| suprapack list | List installed packages |
| suprapack search \<name\> | Search for a package |
| suprapack update | Update all installed packages |
| suprapack update \<name\> | Update a single package |
| suprapack list_files \<name\> | List files installed by a package |
| suprapack info \<name\> | Show information about a package |

---

## 🛠 Supramake — Project Compilation in SupraVim

**supramake** is the build tool behind SupraVim's `F5` / `F6` / `F7`. It finds your
build system on its own — Makefile, Meson, CMake, Ninja, Taskfile — and can also
build a project that has no build file at all (C, C++, Vala, Python, Rust, Shell,
Assembly).

Used as a shell command it works like `make`, but **finds the nearest build file by
itself**, no matter how deep you are in the project (alias `smake`):

```bash
supramake run
supramake run -- 5 4 3 2 1
```

👉 The full documentation — slots, the panel, FuzzyMake, quickfix and the CLI
options — is on its own page: **[SupraMake](SupraMake)**.

---

## 🐻 Suprabear — Fast compile_commands.json Generator

Suprabear is a lightning-fast generator for `compile_commands.json` files, essential for language servers and code analysis tools.

### What is compile_commands.json?

This file provides detailed information about how each translation unit (source file) in a project is compiled. It includes compiler flags, include paths, and macros, allowing tools like language servers (LSPs) and code analyzers to accurately parse and understand your codebase.

### Features

- **autobear**: automatic generation of **compile_commands.json**  
- Supports fast and accurate detection of the project root  
- Much faster than compiledb and bear  

### Enable or disable autobear

```bash
supravim --enable autobear
supravim --disable autobear
```

---

## 📏 SupraNorm — Norminette Plugin

SupraNorm is a code style checker for 42 school projects.

- Disable permanently:

```bash
supravim --disable norminette
```

- Install via:

```bash
suprapack install plugin-norminette
```

- Temporarily disable for the current session with **Space + F3**.

---

## 🤖 Suprabrain (AI Chat for SupraVim)

Suprabrain is an AI assistant built into SupraVim.  
It can:

- Provide information about SupraVim  
- Install programs or plugins  
- Change your theme  
- Enable or disable options  
- Answer your questions  

Install it with:

```bash
suprapack install suprabrain
```

![Suprabrain Example](images/suprabrain.png)

---

## 🎮 Discord Rich Presence

SupraVim can display your current activity on Discord in real time (open file, language, etc.).

This feature is optional and conditionally compiled (`-DDISCORD_PRESENCE`).  
It is managed by **supravim-server**, which runs in the background while Vim is open.
