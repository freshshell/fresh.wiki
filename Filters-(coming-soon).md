**This feature is [currently being worked on](https://github.com/freshshell/fresh/pull/40) and will be available soon.**

---

Filters allow you to run specified files through arbitrary commands at build time.

# Examples

## ERB

Setting name and email with environment variables in [`notmuch-config.erb`][not_much].

`fresh config/notmuch-config.erb --file=~/.notmuch-config --filter=erb`

```
[user]
name=<%= ENV["NAME"] %>
primary_email=<%= ENV["EMAIL"] %>
```

## GnuPG

Decrypting files with GnuPG.

`fresh encrypted_file.asc --filter=gpg`

[not_much]: https://github.com/neersighted/dotfiles/blob/be3237767aaca635d30c15ee24eb956fe4a7c8a2/config/notmuch-config.erb