# Install Neovim Globally

## Linux

neovims installation instructions can be found
[here](https://neovim.io/doc/install/),

```bash
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
sudo rm -rf /opt/nvim-linux-x86_64
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz
```

to install neovim globally we must symlink the desired folders

```bash
# Neovim installation directory
NVIM_DIR=/opt/nvim-linux-x86_64

mkdir -pv /usr/local/bin
mkdir -pv /usr/local/lib

ln -sfnvT "$NVIM_DIR/bin/nvim" /usr/local/bin/nvim
ln -sfnvT "$NVIM_DIR/lib/nvim" /usr/local/lib/nvim
```

optionally for a the desktop

```bash

# Symlink the optional files
mkdir -pv /usr/local/share/applications
mkdir -pv /usr/local/share/icons/hicolor/128x128/apps
mkdir -pv /usr/local/share/man/man1

ln -sfnvT \
    "$NVIM_DIR/share/applications/nvim.desktop" \
    /usr/local/share/applications/nvim.desktop

ln -sfnvT \
    "$NVIM_DIR/share/icons/hicolor/128x128/apps/nvim.png" \
    /usr/local/share/icons/hicolor/128x128/apps/nvim.png

ln -sfnvT \
    "$NVIM_DIR/share/man/man1/nvim.1" \
    /usr/local/share/man/man1/nvim.1
```
