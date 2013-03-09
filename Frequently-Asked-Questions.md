## Command Not Found

``` sh
$ fresh
zsh: command not found: fresh

# OR

$ fresh
bash: fresh: command not found
```

### Solution

#### Bash

``` sh
~/bin/fresh freshshell/fresh contrib/source-build.sh --file=~/.bashrc
```

#### Zsh

``` sh
~/bin/fresh freshshell/fresh contrib/source-build.sh --file=~/.zshrc
```