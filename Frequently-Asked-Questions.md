## Command Not Found

``` sh
$ fresh
zsh: command not found: fresh

# OR

$ fresh
bash: fresh: command not found
```

### Solution

Add `~/bin` to your `$PATH`. Add the following to your `~/.bashrc` or `~/.zshrc`:

``` sh
export PATH="~/bin:$PATH"
```