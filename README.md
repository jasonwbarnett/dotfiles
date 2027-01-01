# dotfiles

zsh is the default shell. The aliases in `bash/aliases.sh` are shared, so they
work in both zsh and bash.

## Install

Install these first:

- git, curl and zsh
- [neovim](https://neovim.io)
- [mise](https://mise.jdx.dev), which installs the CLI tools

Then clone the repo and run `sync-dot`:

```bash
git clone https://github.com/jasonwbarnett/dotfiles.git ~/src/dotfiles
~/src/dotfiles/bin/sync-dot
```

If a file is already in the way, `sync-dot` renames it to `<name>.backup-<date>` before linking.

Make zsh the default shell (already the case on macOS), then log out and back in:

```bash
chsh -s "$(command -v zsh)"
```

## Sync

Commit and push a change on one machine, then run this on the others:

```bash
sync-dot
```

It pulls the repo, links any new files, and installs missing tools and plugins. It also
updates the zsh and neovim plugins. `sync-dot --no-pull` does the same without pulling, which is
handy for trying a change before you commit it.

`sync-dot` doesn't upgrade tools that are already installed. For that, run `mise upgrade`.

To add:

- **a file:** put it in the repo and add a line to `links` in `bin/sync-dot`
- **a CLI tool:** add it to `mise/dotfiles.toml`. `mise use -g` is for tools you only want on one machine

Put machine-specific zsh settings in `~/.zshrc.local`, which isn't tracked.

## Extras

starship's icons need a [Nerd Font](https://www.nerdfonts.com), unless your terminal has
them built in, as Ghostty does.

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

### bash

The aliases in `bash/aliases.sh` are linked to `~/.bash_aliases`, which the stock `~/.bashrc`
on Debian and Ubuntu loads. On macOS, load it yourself:

```bash
echo "[[ -f ~/.bash_aliases ]] && source ~/.bash_aliases" >> ~/.bash_profile
```

## Having issues?

For neovim plugin problems, try deleting the `~/.vim` directory completely, then run `sync-dot`
to reinstall them.
