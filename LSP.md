# 🧠 LSP — Language Server Protocol

Supravim integrates LSP support automatically via the **supravim-server**.
When you open a file, Supravim detects its type and looks for a compatible LSP installed on your system.
If none is found, a notification lets you install one with a single click.

---

## Supported LSP servers

| Language | Server |
|----------|--------|
| **C / C++** | clangd |
| **C / C++** | ccls |
| **C3** | c3lsp |
| **Vala** | vala-language-server |
| **Python** | Pylance (pyright) |
| **Python** | pylsp |
| **Rust** | rust-analyzer |
| **Go** | gopls |
| **Lua** | lua-language-server |
| **TypeScript / JavaScript** | typescript-language-server |
| **Bash** | bash-language-server |
| **Java** | jdtls |
| **Kotlin** | kotlin-language-server |
| **C#** | omnisharp |
| **Nim** | nimlangserver |
| **Zig** | zls |
| **Dart** | dart language-server |
| **Vue** | vue-language-server |
| **HTML** | html-languageserver |
| **CSS** | css-languageserver |
| **JSON** | vscode-json-languageserver |
| **YAML** | yaml-language-server |
| **TOML** | taplo |
| **Markdown** | marksman |
| **Meson** | meson-lsp |
| **CMake** | cmake-language-server |
| **PHP** | intelephense |
| **Vim script** | vim-language-server |
| **SQL** | sql-language-server |
| **Terraform / HCL** | terraform-ls |
| **Docker** | dockerfile-language-server |
| **Ansible** | ansible-language-server |
| **Tailwind CSS** | tailwindcss-language-server |
| **Jinja2** | jinja-lsp |
| **ASM** | asm-lsp |
| **Blueprint** | blueprint-compiler |

---

## Installing C / C++ LSP

For C and C++ projects, **clangd** is the recommended LSP. Install it via your system package manager for the most stable experience:

```bash
# Debian / Ubuntu
sudo apt install clangd

# Fedora
sudo dnf install clang-tools-extra

# Arch
sudo pacman -S clang

# macOS
brew install llvm
```

ccls is also supported as a fallback if clangd is not available.

---

## Add a custom LSP server

To register a custom LSP, drop a JSON file in:

```
~/.local/share/supravim/lsp.d/
```

The filename can be anything ending in `.json`. User files take priority over system-installed ones — if a name matches an existing server, yours wins.

**Format:**

```json
{
  "name": "my-lsp",
  "command": "my-language-server,--stdio",
  "allowed": "myext,myfiletype",
  "test_command": "my-language-server --version",
  "command_help": "npm install -g my-language-server",
  "priority": 0
}
```

| Field | Required | Description |
|-------|----------|-------------|
| name | yes | Unique name for this server |
| command | yes | Command and arguments, separated by commas |
| allowed | yes | Comma-separated list of filetypes this server handles |
| test_command | no | Command run to verify the server actually works |
| command_help | no | Install command shown in the notification popup |
| priority | no | Higher value = tried first when multiple servers match (default 0) |

**Example — Ansible LSP:**

```json
{
  "name": "ansible-lsp",
  "command": "ansible-language-server,--stdio",
  "allowed": "yaml.ansible,ansible",
  "test_command": "ansible-language-server --version",
  "command_help": "npm install -g @ansible/ansible-language-server"
}
```

---

![vala-support](images/vala-support.gif)

## LSP shortcuts

| Action | Shortcut |
|--------|----------|
| Go to definition | Ctrl + Up |
| Go back | Ctrl + Down |
| Hover documentation | Ctrl + Space |
| Rename symbol | F2 |
| Diagnostics | Space + d |

---

## Troubleshooting

If the LSP doesn't start on a C project, make sure clangd or ccls is installed and in your PATH.

For Makefile projects, enable **autobear** to automatically generate `compile_commands.json`:

```bash
supravim --enable autobear
```
