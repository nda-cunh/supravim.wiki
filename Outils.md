## Debug
---------------

Le débogage s'effectue avec CTRL-F5.
N'oubliez pas de compiler avec les flags `-g` ou `-g3` pour obtenir des informations plus approfondies.

Si votre programme est lancé via un makefile, Vim ne trouvera pas votre exécutable, il faudra le fournir à gdb avec `file monexe`.

Vous pouvez également quitter le mode avec Ctrl+Q tout comme le terminal.

**En résumé**

- Compiler avec -g
- Faites Ctrl+F5 pour lancer le debugger
- entrer la commande **file chemin/de/votre/executable**
  par exemple **file ../a.out**
- Et c'est tout ! Bon deboguage 

![image](images/gdb.png)

## Terminal
---------------

Accessible avec: **`<Shift + t>`**

Pour lire l'historique repasser en mode normal (**`<Echap>`**), pour réecrire dedans repasser en mode insert (**`i`**)

**`<Ctrl + Q>`** ou la commande **`q`** pour le fermer

Les regles **`run run2 run3`** de votre makefile sont executable dans le terminal, avec les touches **F5**, **F6**, **F7**

![image](images/terminal.png)


## FuzzySearch
---------------

La recherche avec Fuzzy est un outil puissant qui permet de naviguer et de rechercher rapidement dans leurs fichiers, buffers et commandes Vim.
Cela améliore considérablement la productivité en permettant des recherches rapides et précises.

### Rechercher une occurence dans tout les fichiers (grep)

`<Ctrl> + f`   ou   `<Space> + g` (grep)

![image](images/FuzzyGrep.png)

### Rechercher un fichier dans le project

`<Space> + f` (files)

> `<ctrl> + s` open selected file in horizontal spliting
>
> `<ctrl> + v` open selected file in vertical spliting
>
> `<ctrl> + t` open selected file in new tab page

![image](images/FuzzyFile.png)


### Rechercher dans les buffers vim (fichier ouvert)

`<Space> + b` (buffer)
ou
`<Space><Space>`

### Executer une target (supramake)

`<Space> + <F5>`

Avec FuzzyMake il est possible d'executer une regle ou target fournis par supramake
par exemple un Makefile ou un meson.build 

![image](images/fuzzyMake.png)
