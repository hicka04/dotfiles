# dotfiles
## Install mise
```
curl https://mise.run | sh
```

## Clone
### Connect to GitHub using ssh
https://docs.github.com/ja/authentication/connecting-to-github-with-ssh

### Get
```
git clone git@github.com:hicka04/dotfiles.git $HOME/ghq/github.com/hicka04/dotfiles
```

## Bootstrap
```
export MISE_CONFIG_DIR=$HOME/ghq/github.com/hicka04/dotfiles/.config/mise
$HOME/.local/bin/mise bootstrap
```

Reboot
