# 🍎 macOS Installation

To install SupraVim on macOS, you first need 🍺 **Homebrew**, the macOS package manager.

Install Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then install all required dependencies:

```bash
brew install vala pkg-config gcc glib-networking gtk4 curl wget git ccls openssh openssl meson ninja fakeroot
```

You can now run the standard installer:

```bash
curl https://gitlab.com/nda-cunh/SupraVim/-/raw/master/install.sh | sh
```

---

## ⚠️ Dependency issues

If SupraVim refuses to install because it cannot find its dependencies, you'll need to compile the packages yourself.
The following script builds all required suprapack packages from source:

```bash
curl https://gitlab.com/nda-cunh/SupraVim/-/raw/master/create_package.sh | bash
```

Feel free to share those packages with others so they don't have to rebuild them!

---

## 🎨 Color theme issues

![image](images/mac_color.png)

If your color themes look broken or washed out, the default macOS terminal does not support true colors.

Switch to a proper terminal emulator — for example [iTerm2](https://iterm2.com/).
