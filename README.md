# dotfiles

yabai, skhd, Neovim, kitty and zsh on my Mac.

<table>
  <tr>
    <td><img src="screenshots/desktop-light.png" alt="Desktop in light mode"></td>
    <td><img src="screenshots/desktop-dark.png" alt="Desktop in dark mode"></td>
  </tr>
  <tr>
    <td align="center">Light (Catppuccin Latte)</td>
    <td align="center">Dark (Catppuccin Mocha)</td>
  </tr>
</table>

## Install

```bash
git clone https://github.com/bassepeder/dotfiles.git ~/dotfiles
cd ~/dotfiles
brew bundle
./install.sh
```

`install.sh` symlinks the configs and downloads the Commodore 64 font.

## Theme

kitty, Neovim, delta, lazygit, bat and btop share a theme, Catppuccin or Modus, and follow the system's light or dark mode.

```bash
theme set modus
theme set catppuccin dark
theme font c64
```

In Neovim it's `:Theme` and `:Font`.

## cmode

A separate Ghostty window for writing C, with a bare prompt and a small Neovim config without plugins in `nvim-c/`. Press `?` in it for the keys.

<p align="center"><img src="screenshots/cmode-c64.png" width="60%" alt="cmode"></p>
<p align="center"><code>cmode</code></p>

```bash
cmode
cmode ~/src/kilo
cmode --no-crt
cmode --no-c64
```

## Local overrides

Machine-specific settings go in `~/.zshrc.local`, `~/.gitconfig.local` and `~/.yabairc.local`, which are sourced if they exist.
