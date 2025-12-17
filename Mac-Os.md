Pour commencer l'installation de supravim vous aurez besoin de 🍺 **Brew** un gestionnaire de package pour MacOs pour l'installer:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Ensuite installer tout ces packages:

```bash
brew install vala pkg-config gcc glib-networking gtk4 curl wget git ccls openssh openssl meson ninja fakeroot
```

voilà vous pouvez faire une installation classique:

```bash
curl https://gitlab.com/nda-cunh/SupraVim/-/raw/master/install.sh | sh
```

⚠ Attention

il se peut que supravim refuse de s'installer car il ne trouve pas ses dependances dans ce cas vous devez compiler vous mêmes vos packages
voici un script qui permet de créé tout les packages suprapack.

```bash
curl https://gitlab.com/nda-cunh/SupraVim/-/raw/master/create_package.sh | bash
```

n'hésitez pas à me donner ses packages pour que d'autre n'aient pas à le faire !

![image](images/mac_color.png)

si vos themes de couleurs sont horrible, c'est que le terminal de macos par default ne supporte pas les couleurs. changer de terminal !
par exemple installer ITerm2 https://iterm2.com/
