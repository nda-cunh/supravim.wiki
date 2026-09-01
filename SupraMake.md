# 🛠 SupraMake — Build & Run

SupraMake is the build layer of SupraVim. It wraps the `supramake` CLI, finds your
build system on its own, runs it asynchronously in a floating terminal, and parses
the output into the quickfix list.

Everything is driven by **slots**: `F5`, `F6` and `F7` each remember *their own*
rule or command, **per project**. `F5` can be `make run` in one repo and
`cargo test` in the next — nothing to reconfigure when you switch.

---

## ⚡ Quick start

| Shortcut | Action |
|----------|--------|
| **F5** / **F6** / **F7** | Run the slot |
| **Space + F5** / **F6** / **F7** | Open the panel on that slot |
| **Space + f + F5** | FuzzyMake — fuzzy list of every slot |
| `:Make <rule>` | Run a rule directly |

The first time you press **F5** the slot is empty, so the panel opens instead of
running anything. Pick a rule, press **Enter**, and from then on `F5` replays it.

---

## 🎛️ The panel

![SupraMake panel](images/supramake_panel.png)

The panel has **two pages**, shown as tabs in the title bar. Switch with **Ctrl + T**,
or click a tab.

### Page 1 — SupraMake (rules)

Runs a rule of your build system.

| Zone | What it does |
|------|--------------|
| **Search** | Fuzzy-filters the rule list as you type |
| **Rules** | Every rule found by `supramake --print-rules` |
| **Command** | Live preview of the exact command line that will run |
| **Arguments** | Arguments for **this rule**, remembered per rule |
| `--run` | Pass `--run` so the built binary is executed |
| `Valgrind` | Run under Valgrind (`--mode-valgrind`) |
| **▶ Run** | Launch |

The arguments, the `--run` toggle and the `Valgrind` toggle are stored **per rule**,
so each rule keeps its own setup.

### Page 2 — Command

Runs any shell line instead of a build rule.

![SupraMake command page](images/supramake_command.png)

| Zone | What it does |
|------|--------------|
| **Command** | The line to run — full shell syntax (`ls -la && ./main`) |
| **History** | The last 50 commands of this project, most recent first |
| `Quickfix` | Parse the output into the quickfix list (on by default) |
| `Auto-close` | Close the output popup automatically when the command succeeds |
| **▶ Run** | Launch |

Browse the history with **↑ / ↓** — the line is loaded into the field as you move,
and going back past the top restores what you were typing. Press **d** on an entry
to forget it.

#### Vim commands

If the line starts with `:`, it runs **inside Vim** instead of the shell, and the
field title switches to *Vim command*:

![SupraMake vim command](images/supramake_vimcmd.png)

```vim
:call g:FunctionVim()
```

Handy for slots like `:wq`, `:LspRestart`, or any function of your own.

### Slot manager

Press **Ctrl + S** anywhere in the panel to open the slot list.

| Key | Action |
|-----|--------|
| ⏎ | Open that slot |
| **r** | Rename the slot |
| **n** | Create a new slot |
| **d** | Delete the slot (the last remaining one cannot be deleted) |
| Esc / Ctrl + S | Back to the panel |

A slot named after a function key (`F5` … `F12`) is reachable directly: pressing
that key **inside the panel** jumps straight to it.

### Key reference

| Key | Action |
|-----|--------|
| ↑ / ↓ | Move in the rule list (page 1) or the history (page 2) |
| Tab / Shift + Tab | Next / previous field |
| **Ctrl + T** | Switch page (rules ⟷ command) |
| **Ctrl + S** | Slot manager |
| ⏎ | Run |
| **d** | Forget the history entry under the cursor (page 2) |
| F5 … F12 | Jump to the slot with that name |
| Esc / Ctrl + Q | Close the panel |

Mouse works too: click a rule, click a tab, scroll the lists.

---

## 🔍 FuzzyMake

**Space + f + F5** opens a fuzzy picker over the slots, showing the exact command
line each one will run:

| Mark | Meaning |
|------|---------|
| `⚙` | supramake rule |
| `$` | shell command |
| `:` | Vim command |
| `·` | empty slot |

Select one to run it.

---

## 📺 The output

Builds run **asynchronously** in a floating terminal — Vim stays usable. The title
bar shows the rule and, once finished, its status.

![SupraMake output](images/supramake_output.png)

- **Any key** closes the popup — except `y`, `v` and `V`, kept so you can select and copy
- **Ctrl + Q** closes it *and* opens the quickfix list when there are errors or warnings
- The popup can be dragged and resized, and follows the terminal when you resize it
- A notification reports the result: *Finished without errors*, the error/warning
  count, or the exit code

Open buffers are saved (`:wall`) before every run, and a second build is refused
while one is still going.

### Quickfix

Output is parsed with an errorformat covering **gcc**, **clang** and **valac**
(errors, warnings and notes, with or without a column). The quickfix list is
titled after the rule, so `:copen` shows what produced it.

Turn it off per command slot with the `Quickfix` toggle.

---

## ⌨️ The `:Make` command

```vim
:Make              " run the `all` rule
:Make clean        " run a rule
:Make run 42 13    " run a rule with arguments
:Make !ls -la      " run a shell command
```

Rule names complete with **Tab**.

---

## 📥 Passing arguments

Declare `$(ARGS)` in your Makefile:

```makefile
all:
	echo Hello $(ARGS)
```

Then set them from the panel's **Arguments** field, from `:Make`, or globally:

```vim
:SetArgv 5 4 3 2 1
```

From the shell:

```bash
supramake run -- 5 4 3 2 1
# or
export ARGS="5 4 3 2 1"
smake
```

---

## 🖥️ Outside SupraVim

`supramake` (alias `smake`) works like `make`, but **finds the nearest build file
by itself** — no more `make: *** No rule to make target` because you were two
directories deep.

| Option | Description |
|--------|-------------|
| `--run` | Run the produced executable |
| `--mode-valgrind` | Run it under Valgrind |
| `--run-clean` | Clear the screen before running |
| `--print-rules` | List the rules of the project |
| `--project-path` | Print the detected project root |
| `-i`, `--info` | Show information about a target |
| `--make-help` / `--meson-help` | Help for the detected build file |
| `--force-meson` | Force the Meson backend |

### Supported build systems

- **Makefile**
- **meson.build**
- **CMakeLists.txt**
- **build.ninja**
- **Taskfile**

Without any build file, supramake autodetects the sources and builds them itself —
**C**, **C++**, **Vala**, **Python**, **Rust**, **Shell** and **Assembly** — exposing
default `run` and `run2` targets.

---

## 💾 Where it is stored

Slots, arguments, toggles and history live in:

```
~/.cache/supravim/supramake.json
```

keyed by project root, so every project keeps its own setup. Delete the file to
start over.
