# ✨ Supravim
---

**Supravim** is a modern wrapper around **Vim**, designed to simplify configuration, customization, and daily use. 
You can use it directly from the terminal, through its **integrated GUI**, or by editing your `~/.vimrc`.

---

# ⚡ Commands
---

Main command: `supravim` 

- ▶️ `supravim` : Open Vim with default options 
- 📊 `supravim --status` : Show enabled/disabled options 
- 🎨 `supravim --theme <theme>` : Change the Supravim theme 
- ✅ `supravim --enable <option>` : Enable an option 
- ❌ `supravim --disable <option>` : Disable an option 

### 🔌 Plugin Management
- ➕ `supravim --add-plugin <github-url>` : Add a plugin 
- ➖ `supravim --remove-plugin <plugin-name>` : Remove a plugin 
- ✅ `supravim --enable-plugin <plugin-name>` : Temporarily enable a plugin 
- ❌ `supravim --disable-plugin <plugin-name>` : Temporarily disable a plugin 

---

# 🖥️ Supravim GUI
---

Accessible via **F12** in Supravim, right-click **Supravim Settings**, or through your OS menu.

![image](images/menu.png)

---

# 🎨 Themes
---

Default theme: `onedark` 

Available themes: 
**atom**, **catppuccin_mocha**, **kyotonight**, **rosepine**, **tokyostorm**, **catppuccin_frappe**, **dracula**, **molokai**, **rosepine_dawn**, **catppuccin_latte**, **gruvbox**, **onedark**, **rosepine_moon**, **catppuccin_macchiato**, **iceberg**, **onelight**, **tokyonight**


To apply a theme: 
`supravim --theme <theme-name>` 

You can also add custom themes to `~/.vim/colors/`

---

# ⚙️ Options
---

Check current options with: 
`supravim --status` 
To enable or disable options, use:
`supravim --enable <option>` or `supravim --disable <option>`

---

# 🛠️ Add LSP Servers
---

To add a language server, just call: 
`g:AddLspServer(name, ['cmd1', 'cmd2'], ['filetype1', 'filetype2'])` 

example:
```vim
g:AddLspServer('ansible', ['ansible-language-server'], ['ansible', 'yaml.ansible'])
```
The function handles execution internally; no need for `if executable` checks.

---

# 📄 Add lines to vimrc
---

There is a special section at the end of `~/.vimrc` to add custom lines. 
These lines are preserved across Supravim updates. 

Example: 
```vim
#====================== YOUR CONFIG =======================
set relativenumber
#... other set options
```

You can now use supravim --disable name

---
