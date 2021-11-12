# Remove PHP packages

- Remove PHP from the Homebrew Cellar:
```zsh
rm -rf $(brew --cellar)/php
```

- Remove old PHP Launch Agents and daemons, if present:
```zsh
rm -f ~/Library/LaunchAgents/homebrew.mxcl.php*
rm -f /Library/LaunchAgents/homebrew.mxcl.php*
rm -f /Library/LaunchDaemons/homebrew.mxcl.php*
```

- Remove the deprecated `homebrew/php` tap, if present:
```zsh
brew untap homebrew/php
```

- Remove the deprecated `exolnet/deprecated` tap, if present:
```zsh
brew untap exolnet/deprecated
```

- Run brew cleanup:
```zsh
brew cleanup
```