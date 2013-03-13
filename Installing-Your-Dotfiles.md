During the `fresh` [install script] fresh checks for a `FRESH_LOCAL_SOURCE` variable and tries to clone a GitHub repo with the same name into `~/.dotfiles`. This means your entire dotfiles can be set up on a brand new machine by simply installing `fresh` with the variable set.

For example the following lines are used to install entire configurations on clean machines:

``` sh
# twe4ked's dotfiles
FRESH_LOCAL_SOURCE=twe4ked/dotfiles bash -c "`curl -sL get.freshshell.com`"

# jasoncodes' dotfiles
FRESH_LOCAL_SOURCE=jascondes/dotfiles bash -c "`curl -sL get.freshshell.com`"
```

We recommend installing your own dotfiles in this way.

[install script]: https://github.com/freshshell/fresh/blob/master/install.sh