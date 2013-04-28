Filters allow you to run specified files through arbitrary commands at build time.

# Examples

## ERB

Setting name and email with environment variables in `gitconfig.erb`.

``` sh
# ~/.freshrc
fresh config/gitconfig.erb --file=~/.gitconfig --filter=erb
```

``` erb
# ~/.dotfiles/config/gitconfig.erb
[user]
name=<%= ENV["NAME"] %>
email=<%= ENV["EMAIL"] %>
```

## Include/Exclude based on OS/Host

``` sh
# ~/.freshrc
if [[ "$(uname)" == "Darwin" ]]; then
  fresh systems/darwin.sh
fi
```

``` sh
# ~/.freshrc
if [[ "$(hostname -s)" == "aremotemachine.com" ]]; then
  fresh systems/remote.sh
fi
```

## GnuPG

Decrypting files with GnuPG.

``` sh
# ~/.freshrc
fresh encrypted_file.asc --filter=gpg
```

## Replacing content in a sourced file with `sed`

You can use `sed` to apply a regular expression replacement to source file.
Here’s an example to replace a placeholder username with your actual username:

``` sh
# ~/.freshrc
fresh gitconfig --file --filter="sed 's/_USER_/$USER/g'"
```

## Sourcing part of a file with `sed`

You can use `sed` to grab parts of a file. Here is an example of getting [`rbenv` initialization lines](https://github.com/jasoncodes/dotfiles/blob/452fb01/shell/profile#L224-L227). We've also locked the file to a certain git ref in case the line numbers change.

``` sh
# ~/.freshrc
fresh jasoncodes/dotfiles shell/profile --ref=452fb01 --filter='sed -n 224,227p'
```