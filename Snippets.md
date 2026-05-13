---
title: Snippets
---
# Documentation Snippets - SupraVim

Un snippet est un modèle de code réutilisable qui peut être inséré rapidement dans votre éditeur.

Voici comment configurer et créer vos propres snippets.

Ajoutez vos snippets dans des fichiers JSON dans le dossier `~/.config/supravim/snippets/`.
Chaque fichier peut contenir plusieurs snippets organisés par préfixe. Voici la structure de base d'un snippet :

le fichier doit être avec ce format:

language.json, par exemple 'c.json' pour les snippets en C, 'python.json' pour les snippets en Python, etc.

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

---

## Exemples et Recettes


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

### Insertion du nom du fichier
Utilisez `$TM_FILENAME_BASE` pour récupérer le nom du fichier

```json
{
  "filename": {
    "prefix": ["fname"],
    "body": "$TM_FILENAME_BASE"
  }
}
```

### Manipulation du texte sélectionné (`$TM_SELECTED_TEXT`)
Pratique pour entourer un élément existant

```json
{
  "log": {
    "prefix": ["log"],
    "body": "console.log(${1:$TM_SELECTED_TEXT});"
  }
}
```

### Variables d'environnement via Vim Script
Vous pouvez appeler n'importe quelle variable Vim ou environnement.

```
{
  "user": {
    "prefix": "username",
    "body": "${VIM:\\$USER}"
  }
}
```

### Génération dynamique via Python (UUID)
Exemple d'appel système complexe pour générer un identifiant unique.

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
