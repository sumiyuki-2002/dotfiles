# dotfiles
```sh
git clone https://github.com/sumiyuki-2002/dotfiles.git "$HOME/.dotfiles" &&
  cd "$HOME/.dotfiles" &&
  /opt/homebrew/bin/brew bundle --file=Brewfile &&
  mkdir -p "$HOME/Library/Application Support/Code/User" &&
  git config --file "$HOME/.gitconfig" --add include.path '~/.dotfiles/gitconfig' &&
  ln -s "$PWD/starship.toml" "$HOME/.config/starship.toml" &&
  ln -s "$PWD/zshrc" "$HOME/.zshrc" &&
  ln -s "$PWD/vscode-settings.json" "$HOME/Library/Application Support/Code/User/settings.json"
```

GitHub CLIに未ログインの場合は`gh auth login`を実行する。GitのHTTPS認証にGitHub CLIを使う場合は`gh auth setup-git`を実行する。
