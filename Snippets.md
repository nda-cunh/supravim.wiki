---
title: Snippets
---
# Snippets — SupraVim

A snippet is a reusable code template that can be inserted quickly in your editor.

## Adding custom snippets

Place your snippet files in:

```
~/.config/supravim/snippets/
```

Each file should be named after the language it targets: `c.json`, `python.json`, etc.

### Snippet format

```json
{
  "snippetName": {
    "prefix": ["trigger1", "trigger2"],
    "body": [
      "line 1 of the snippet",
      "line 2 of the snippet",
      "$0"
    ],
    "description": "Description of the snippet."
  }
}
```

`$0` marks the final cursor position after the snippet is inserted. `$1`, `$2`, … are tab stops.

---

## Examples

### Class template

```json
{
  "Class": {
    "prefix": ["class"],
    "body": [
      "/**",
      " * `author ${VIM:\\$USER}",
      " */",
      "class $1 ${2:extends ${3:Parent} }{",
      "\tconstructor() {",
      "\t\t$0",
      "\t}",
      "}"
    ],
    "description": "Class definition template."
  }
}
```

---

### Insert the filename

Use `$TM_FILENAME_BASE` to get the current filename without its extension:

```json
{
  "filename": {
    "prefix": ["fname"],
    "body": "$TM_FILENAME_BASE"
  }
}
```

---

### Wrap selected text (`$TM_SELECTED_TEXT`)

Useful for surrounding an existing selection:

```json
{
  "log": {
    "prefix": ["log"],
    "body": "console.log(${1:$TM_SELECTED_TEXT});"
  }
}
```

---

### Environment variables via Vim script

You can reference any Vim or environment variable:

```json
{
  "user": {
    "prefix": "username",
    "body": "${VIM:\\$USER}"
  }
}
```

---

### Dynamic generation via Python (UUID)

Example using a system call to generate a unique identifier:

```json
{
  "uuid": {
    "prefix": "uuid",
    "body": [
      "${VIM:system('python -c \"import uuid, sys;sys.stdout.write(str(uuid.uuid4()))\"')}"
    ]
  }
}
```
