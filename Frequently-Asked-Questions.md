## Command Not Found

``` sh
$ fresh
bash: fresh: command not found
# OR

$ fresh
zsh: command not found: fresh

```

### Solution

#### Bash

``` sh
~/bin/fresh freshshell/fresh contrib/source-build.sh --file='~/.bashrc'
```

#### Zsh

``` sh
~/bin/fresh freshshell/fresh contrib/source-build.sh --file='~/.zshrc'
```