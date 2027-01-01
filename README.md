# dotfiles
## Install mise
```
curl https://mise.run | sh
```

## Install ghq
```
mise use -g ghq
```

## Clone
### Connect to GitHub using ssh
https://docs.github.com/ja/authentication/connecting-to-github-with-ssh

### Get
```
ghq get git@github.com:hicka04/dotfiles.git
```

## Configure env
```
mkdir -p $HOME/Library/LaunchAgents/
ln -s $HOME/ghq/github.com/hicka04/dotfiles/setenvs.plist $HOME/Library/LaunchAgents/dev.hicka04.setenvs.plist
launchctl load $HOME/Library/LaunchAgents/dev.hicka04.setenvs.plist
```

Reboot

## Configure zsh
```
sudo ln -s $DOTFILES_HOME/zshenv /etc/zshenv
```

Relaunch terminal

```
mkdir -p $(dirname $HISTFILE) && touch $HISTFILE
```

## Install commands and apps
```
mise install
mise bootstrap packages apply
```

## Configure git
```
git config --file $XDG_CONFIG_HOME/git/config.local user.name hicka04
git config --file $XDG_CONFIG_HOME/git/config.local user.email hicka04@gmail.com
```

## Configure karabiner
```
ln -s $XDG_CONFIG_HOME/karabiner ~/.config/karabiner
```

## Configure Xcode
### Color theme
```
mkdir -p ~/Library/Developer/Xcode/UserData/FontAndColorThemes/
ln -s ~/ghq/github.com/hicka04/dotfiles/Xcode/Monokai.xccolortheme ~/Library/Developer/Xcode/UserData/FontAndColorThemes/Monokai.xccolortheme
```
