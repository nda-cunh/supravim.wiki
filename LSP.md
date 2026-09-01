# 🧠 LSP — Language Server Protocol

Supravim integrates LSP support automatically via the **supravim-server**.
When you open a file, Supravim detects its type and looks for a compatible LSP installed on your system.
If none is found, a notification lets you install one with a single click.

---

## Add a custom LSP server

### With Supravim-GUI

Use Supravim-GUI to manage LSP servers. Open the **LSP** tab and click **Add Server** to register a new one.

![supravim-gui-lsp](images/lsp.png)

### With a JSON file manually

or to register a custom LSP manually, drop a JSON file in:

```
~/.config/supravim/lsp.d
```

The filename can be anything ending in `.json`. User files take priority over system-installed ones — if a name matches an existing server, yours wins.

**Format:**

```json
{
  "name": "my-lsp",
  "command": "my-language-server,--stdio",
  "allowed": "myext,myfiletype",
}
```

| Field | Required | Description |
|-------|----------|-------------|
| name | yes | Unique name for this server |
| command | yes | Command and arguments, separated by commas |
| allowed | yes | Comma-separated list of filetypes this server handles |

**Example — Ansible LSP:**

```json
{
  "name": "ansible-lsp",
  "command": "ansible-language-server,--stdio",
  "allowed": "yaml.ansible,ansible",
}
```

---

![vala-support](images/vala-support.gif)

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
| **Docker** | docker-langserver |
| **Ansible** | ansible-language-server |
| **Tailwind CSS** | tailwindcss-language-server |
| **Jinja2** | jinja-lsp |
| **ASM** | asm-lsp |
| **Blueprint** | blueprint-compiler |

## Troubleshooting

If the LSP doesn't start on a C project, make sure clangd or ccls is installed and in your PATH.

For Makefile projects, enable **autobear** to automatically generate `compile_commands.json`:

```bash
supravim --enable autobear
```
