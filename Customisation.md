# ✨ Supravim
---

**Supravim** is a modern wrapper around **Vim**, designed to simplify configuration, customization, and daily use.
You can use it directly from the terminal, through its **integrated GUI**, or by editing your `~/.vimrc`.

---

# ⚡ Commands
---

Main command: `supravim`

| Command | Description |
|---------|-------------|
| supravim | Open Vim with default options |
| supravim --version / -v | Show the installed Supravim version |
| supravim --status / -s | Show all options with their current values |
| supravim --theme \<theme\> / -t | Change the Supravim theme |
| supravim --enable \<option\> / -e | Enable a boolean option |
| supravim --disable \<option\> / -d | Disable a boolean option |
| supravim --set \<option\>=\<value\> / -S | Set the value of any option |
| supravim --reset \<option\> / -r | Reset an option to its default value |

---

### 🔌 Plugin Management

| Command | Description |
|---------|-------------|
| supravim --add-plugin \<url\> | Add a plugin (GitHub URL, user/repo, or local path) |
| supravim --remove-plugin \<name\> | Remove a plugin |
| supravim --enable-plugin \<name\> | Enable a plugin |
| supravim --disable-plugin \<name\> | Disable a plugin |
| supravim --update-plugin \<name\> | Update a specific plugin |
| supravim --update-plugin-all | Update all unpinned plugins |
| supravim --list-plugin | List all installed plugins |
| supravim --list-plugin --only-disabled | List only disabled plugins |
| supravim --list-plugin --only-pinned | List only pinned plugins |
| supravim --list-plugin --group \<group\> | Filter list by group |

#### 📌 Pinning (lock a plugin to a specific commit)

Pinned plugins are **excluded from `--update-plugin-all`**, useful to freeze a working version.

```bash
supravim --pin-plugin <name>       # Pin to current commit
supravim --unpin-plugin <name>     # Allow updates again
```

#### 🗂️ Groups (organize plugins into sets)

Groups let you enable or disable sets of plugins in one command.

```bash
supravim --add-group <plugin>:<group>     # Add plugin to a group
supravim --remove-group <plugin>:<group>  # Remove plugin from a group
supravim --enable-group <group>           # Enable all plugins in a group
supravim --disable-group <group>          # Disable all plugins in a group
```

---

# 🖥️ Supravim GUI
---

Accessible via **F12** in Supravim, right-click **Supravim Settings**, or through your OS menu.

![image](images/menu.png)

![supravim-gui](images/gui.png)

---

# 🎨 Themes
---

Default theme: `supradeep`

Available themes:
**atom**, **catppuccin_frappe**, **catppuccin_latte**, **catppuccin_macchiato**, **catppuccin_mocha**, **dracula**, **gruvbox**, **iceberg**, **kyotonight**, **onedark**, **rosepine**, **rosepine_dawn**, **rosepine_moon**, **supracool**, **supradark**, **supradeep**, **supraevening**, **supralight**, **supraonedark**, **suprawarm**, **suprawarmer**, **tokyonight**, **tokyostorm**, **vscode**

To apply a theme:
```bash
supravim --theme <theme-name>
```

You can also add custom themes to `~/.vim/colors/`

---

# ⚙️ Options
---

Check current options with:
```bash
supravim --status
```

Options are displayed in a hierarchical, colored view. To modify them:

```bash
supravim --enable <option>          # Set a boolean option to true
supravim --disable <option>         # Set a boolean option to false
supravim --set <option>=<value>     # Set any option to a specific value
supravim --reset <option>           # Reset to default value
```

Example:
```bash
supravim --disable autobear
supravim --enable ft_count_line
```

---

# 📄 Add lines to vimrc
---

There is a special section at the end of `~/.vimrc` to add custom lines.
These lines are **preserved across Supravim updates**.

Example:
```vim
#====================== YOUR CONFIG =======================
set relativenumber
# ... other set options
```
