Zsh completions require completion files to be stored in a directory that is listed in the `$fpath` variable.

The suggested way to load completions using fresh is to add the following to your `.zshrc`:

``` sh
# .zshrc
fpath=(~/.fresh/build/completion $fpath)
autoload -U compinit; compinit
```

Then direct completion files to `~/.fresh/build/completion`:

``` sh
# .freshrc
fresh zsh-users/zsh-completions src --file=completion/
fresh freshshell/fresh contrib/completion/fresh-completion.zsh --file=completion/_fresh
```