# 🌳 SupraTree & SupraWater — File Explorers

Supravim ships with two complementary file explorers.

- **SupraTree** — a persistent sidebar tree, good for browsing and restructuring a project
- **SupraWater** — opens a directory as a plain buffer, good for quick edits and navigation

Both use a **staging model**: edits are previewed first, and only written to disk when you save.

---

## 🌳 SupraTree

Toggle with `Ctrl + G`. The tree opens on the left by default when Supravim starts.

![SupraTree](https://github.com/user-attachments/assets/3d1aa347-4f21-4c64-bf3d-082662a9595c)

### Navigation

| Key | Action |
|-----|--------|
| `Enter` | Open file / expand folder |
| `Ctrl + T` | Open in new tab |
| `Ctrl + H` | Open in horizontal split |
| `Ctrl + V` | Open in vertical split |
| `-` / `Backspace` | Go up to parent directory |
| `P` | Jump to parent folder |
| `{` / `}` | Previous / next sibling |
| `J` / `K` | First / last child |

### Editing the tree

| Key | Action |
|-----|--------|
| `i` | Rename file under cursor |
| `o` | New file (add `/` at the end to create a folder) |
| `O` | New file above cursor |
| `dd` | Mark for deletion |
| `y` / `yy` | Yank (copy) |
| `p` | Paste into selected folder |
| `Ctrl + S` / `:w` | **Apply all changes to disk** |
| `r` | Refresh / sync with VCS |

Changes are color-highlighted before you save — so you can review renames and deletions before committing.

### Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `g:supratree_open_on_startup` | `true` | Open tree on Vim launch |
| `g:supratree_position` | `'left'` | `'left'` or `'right'` |
| `g:supratree_width` | `26` | Tree window width |
| `g:supratree_show_hidden` | `true` | Show hidden files |
| `g:supratree_sync_with_cd` | `true` | Follow Vim's working directory |

### Custom toggle key

```vim
nmap <F2> <Plug>(SupraTreeToggle)
imap <F2> <Plug>(SupraTreeToggle)
```

---

## 🌊 SupraWater

Press `-` from any buffer to open the current file's directory as an editable buffer.

### Keybindings

| Key | Action |
|-----|--------|
| `Enter` / double-click | Open file or directory |
| `Ctrl + T` | Open in new tab |
| `Leader + H` | Open in horizontal split |
| `Leader + V` | Open in vertical split |
| `Ctrl + P` | Preview file |
| `-` / `Backspace` | Parent directory |
| `~` | Jump to `$HOME` |
| `Ctrl + S` | Save changes |
| `p` | Paste |
| `dw` / `db` | Delete filename |
| `yw` / `yb` | Yank filename |
| `u` | Undo |
| `Ctrl + R` | Redo |
| `=` | Toggle sort order |
| `g.` | Toggle hidden files |
| `?` | Help popup |
| `Ctrl + Q` | Quit |

### Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `g:suprawater_show_hidden` | `true` | Show hidden files |
| `g:suprawater_sortascending` | `true` | Sort ascending |
| `g:suprawater_filter_files` | `[]` | Patterns to hide (e.g. `['*.o']`) |
