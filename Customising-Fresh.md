fresh has a number of environment variables controlling where fresh
finds source files and generates its output.

## FRESH\_RCFILE

``` sh
export FRESH_RCFILE="$HOME/.freshrc"
```

This is the fresh configuration file which contains your [`fresh` lines](Directory).

## FRESH\_PATH

``` sh
export FRESH_PATH="$HOME/.fresh"
```

This directory contains source GitHub repositories and the compiled output.
The compiled output files are symlinked from here to their destination by fresh.

## FRESH\_LOCAL

``` sh
export FRESH_LOCAL="$HOME/.dotfiles"
```

The directory to source from when no repo is specified on a `fresh` line.
This will typically be your own dotfiles repository.

## FRESH\_BIN\_PATH

``` sh
FRESH_BIN_PATH="$HOME/Applications/bin"
```

This controls where `--bin` files are located.

## FRESH\_NO\_PATH\_EXPORT

``` sh
FRESH_NO_PATH_EXPORT=1
```

By default fresh adds `$FRESH_BIN_PATH` to your `$PATH`. This option disables that functionality.