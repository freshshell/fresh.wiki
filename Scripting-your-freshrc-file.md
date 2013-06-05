## Conditionally include files based on operating system or hostname

``` sh
# ~/.freshrc
if [[ "$(uname)" == "Darwin" ]]; then
  fresh systems/darwin.sh
fi
```

``` sh
# ~/.freshrc
if [[ "$(hostname -s)" == "myhost" ]]; then
  fresh systems/remote.sh
fi
```
