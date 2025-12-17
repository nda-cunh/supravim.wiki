# Tips

## MultiCursor
------------------

Vim ne possede pas de fonction MultiCursor par default car il est possible d'utiliser d'autre technique de substitution tout aussi puissante.

### MultiLigne
------------------

- Activer le VisualBlock et selectionner plusieurs lignes
- Shift - I
- Editer vos modification et entrer <Echap> ou sauvegarder avec ctrl+S

```vim
(<Ctrl>+V)(Shift>+I)coucou(<Esc>)
```

![multi_visua](images/multi_visua.gif)


### MultiWord
------------------

- faites une recherche de ce que vous voulez changer par exemple /int
- faites les touches `cgn`
- Modifiez, quand vous avez terminé faites <Echap>
- Faites `.` pour appliquer a la prochaine occurence
- Faites `n` pour sauter une occurence
```vim
/int<Enter>cgn float<Echap>..n.
```

![multiword](images/multiword.gif)

### Substitution
------------------

Vous pouvez également séléctionner du texte et faire un recherche/remplace

- Activer Visual Line (Shift-V) ou Selectionner avec la souris.
- aussitôt faites `:`
- cela devrait ressembler a ``:'<,'>s/``
- pour changer float en int ce sera ``:'<,'>s/float/int``

![substrate](images/substrate.gif)

c'est egalement possible avec ctrl+F ensuite en appuaynt sur <tab> pour passer en mode remplacement
d'ailleurs <Space>R est un raccourci pour faire ctrl+F et passer en mode remplacement directement sur le mot sous le curseur.

![ctrlf](images/search_replace.png)

## Snippets
------------------

Supravim est livré avec des snippets pour vous aider à écrire plus rapidement du code.

> `makefile_c` : makefile pour un projet C
> `makefile_cpp` : makefile pour un projet C++
> `main` : squelette de programme C
> `mainh` : squelette de programme C avec header
> `loop` : boucle for  
> `if` : if statement
> `elif` : if else statement
> `while` : while loop
> `ifndef` : ifndef statement

## Info sur les fonctions
------------------

Pour avoir plus d'information sur une fonction: `<Ctrl + Space>`

(Les commentaires de documentation (au dessus de la fonction), seront affiché)

Parfois il est possible que le lsp bug un bug en C par exemple vous pouvez remplacer CCLS avec clangd

```bash
suprapack add clangd14
```

## Commentaire

Supravim possede plusieurs style de commentaire il suffit d'ajouter un prefix au commentaire

![image](images/better_comment.png)

## Macro
------------------

vous pouvez faire des macros avec `q` qui repetera les touches
par exemple faire une macro qui entoure un TEXTE de std::cout << std::endl;

![macro2](images/macro2.gif)

1. Appuyez sur la touche "q" suivie de la lettre que vous souhaitez utiliser pour nommer votre macro (par exemple, "qp").

2. Appuyez sur "i" pour passer en mode insertion.

3. Saisissez std::cout <<.

4. Appuyez sur "Esc" pour revenir en mode normal.

5. Appuyez sur la touche "a" pour passer en mode insertion après le curseur.

6. Saisissez << text << std::endl.

7. Appuyez sur "Esc" pour revenir en mode normal.

8. Appuyez à nouveau sur la touche "q" pour terminer l'enregistrement de la macro.

Vous pouvez maintenant exécuter cette macro en appuyant sur "@" suivi de la lettre que vous avez choisie pour votre macro (par exemple, "@p"). Cette macro entourera automatiquement ce qui se trouve sous le curseur avec std::cout << et << text << std::endl.


### Github Copilot
------------------

**WARNING**: Apprendre à coder avec CoPilot est une mauvaise idée, c'est un outil de productivité pour les développeurs expérimentés.

Installer avec la commande ou via l'interface graphique de supravim dans la partie plugin 

```
suprapack add plugin-github-copilot
```

Vous n'avez plus qu'a suivre les instruction de configuration en tapant la commande sur vim

`:Copilot setup`

## Tags
------------------

vous pouvez aller directement à une fonction ou define en question en faisant la touche 'Ctrl + UP' sur le symbole, il vous déplacera sur le symbole.
Ctrl+Down retournera en arrière.

(Ctrl+MouseClick fonctionne aussi)

Fonctionne avec les structures, defines et fonctions.
