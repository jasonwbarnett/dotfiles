# dotfiles

zsh is the default shell. The aliases in `bash/aliases.sh` are shared, so they
work in both zsh and bash.

## Requirements

- zsh
- neovim
- [vim-plug](https://github.com/junegunn/vim-plug)

Optional, used by zsh when installed:

- [fzf](https://github.com/junegunn/fzf)
- [zoxide](https://github.com/ajeetdsouza/zoxide)
- [atuin](https://github.com/atuinsh/atuin), for searchable history on Ctrl-R
- [mise](https://mise.jdx.dev)
- [starship](https://starship.rs). Its icons need a [Nerd Font](https://www.nerdfonts.com), unless your terminal has them built in, as Ghostty does

CLI tools, installed with mise. zsh uses eza, fd, bat, fzf, zoxide and atuin when they're there:

```bash
mise use -g starship fd sd ripgrep eza bat delta dust duf btop yq lazygit tealdeer hyperfine fzf zoxide yazi lnav atuin
```

atuin keeps its own history, so bring in what zsh already has. History stays on the
machine unless you log in to a sync server:

```bash
atuin config set bind_up_arrow false  # leave the up arrow to zsh
atuin import zsh
```

mise doesn't have nvtop, the GPU monitor:

```bash
sudo apt install nvtop  # Debian/Ubuntu
brew install nvtop      # macOS
```

zsh plugins, for suggestions and colors as you type:

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.local/share/zsh/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.local/share/zsh/plugins/zsh-syntax-highlighting
```

## Install

`ln -s` won't replace existing files, so move any you already have out of the
way first.

```bash
mkdir -p ~/src ~/.config
git clone https://github.com/jasonwbarnett/dotfiles.git ~/src/dotfiles

ln -s ~/src/dotfiles/zsh/zshrc ~/.zshrc
ln -s ~/src/dotfiles/zsh/zprofile ~/.zprofile
ln -s ~/src/dotfiles/nvim ~/.config/nvim
ln -s ~/src/dotfiles/tmux/tmux.conf ~/.tmux.conf
ln -s ~/src/dotfiles/starship/starship.toml ~/.config/starship.toml
ln -s ~/src/dotfiles/yazi ~/.config/yazi
ln -s ~/src/dotfiles/git/gitconfig ~/.gitconfig
ln -s ~/src/dotfiles/git/gitignore ~/.gitignore

# vim-plug install
curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
nvim +PlugInstall +qa

# yazi plugins, listed in yazi/package.toml
ya pkg install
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
ln -s ~/src/dotfiles/bash/aliases.sh ~/.bash_aliases

# macOS
echo "[[ -f ~/src/dotfiles/bash/aliases.sh ]] && source ~/src/dotfiles/bash/aliases.sh" >> ~/.bash_profile
```

## Having issues?

You may want to try deleting the `~/.vim` directory completely and reinstall
plugins.

  1. `nvim`
  2. `:PlugInstall`
