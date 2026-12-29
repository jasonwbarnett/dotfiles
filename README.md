# dotfiles

zsh is the default shell. The aliases in `bash/aliases.sh` are shared, so they
work in both zsh and bash.

## Requirements

- zsh
- neovim
- [vim-plug](https://github.com/junegunn/vim-plug)

Optional, used by zsh when installed:

- [fzf](https://github.com/junegunn/fzf)
- [fasd](https://github.com/clvv/fasd)
- [mise](https://mise.jdx.dev)

## Install

`ln -s` won't replace existing files, so move any you already have out of the
way first.

```bash
mkdir -p ~/git ~/.config
git clone https://github.com/jasonwbarnett/dotfiles.git ~/git/dotfiles

ln -s ~/git/dotfiles/zsh/zshrc ~/.zshrc
ln -s ~/git/dotfiles/zsh/zprofile ~/.zprofile
ln -s ~/git/dotfiles/nvim ~/.config/nvim
ln -s ~/git/dotfiles/tmux/tmux.conf ~/.tmux.conf
ln -s ~/git/dotfiles/git/gitconfig ~/.gitconfig
ln -s ~/git/dotfiles/git/gitignore ~/.gitignore

# vim-plug install
curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
nvim +PlugInstall +qa
```

Make zsh the default shell (already the case on macOS), then log out and back in:

```bash
chsh -s "$(command -v zsh)"
```

Put machine-specific zsh settings in `~/.zshrc.local`, which isn't tracked.

### bash

To use the aliases in bash too:

```bash
# Debian/Ubuntu: the stock ~/.bashrc loads ~/.bash_aliases
ln -s ~/git/dotfiles/bash/aliases.sh ~/.bash_aliases

# macOS
echo "[[ -f ~/git/dotfiles/bash/aliases.sh ]] && source ~/git/dotfiles/bash/aliases.sh" >> ~/.bash_profile
```

## Having issues?

You may want to try deleting the `~/.vim` directory completely and reinstall
plugins.

  1. `nvim`
  2. `:PlugInstall`
