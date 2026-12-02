# pass-zsh-completion

Zsh completion for [pass](https://www.passwordstore.org/) that hides hidden
files and directories (`.git`, `.extensions`, `.githooks`, `.gitignore`,
`.gpg-id`, `.pi`, backups, …) from `pass show <TAB>` and the other entry
completions.

Based on `_pass` from pass 1.7.4 (GPL-2.0+).

## Install

```zsh
mkdir -p ~/.zsh-completions
cp _pass ~/.zsh-completions/_pass
```

The file must stay named `_pass`: zsh discovers completions by filename.

In `~/.zshrc`, before `compinit`:

```zsh
fpath=($HOME/.zsh-completions $fpath)
autoload -Uz compinit
compinit
```

Open a new shell. `pass show <TAB>` now lists only real password entries.

Large stores: without `LISTMAX=1000` (or similar), zsh asks
"do you wish to see all N possibilities?" before listing. Set it in
`~/.zshrc` if you don't want that prompt.

## Change from upstream

The completion enumerates entries with:

```zsh
find -L "$prefix" -mindepth 1 -name '.*' -prune \
  -o \( -name .git -o -name .gpg-id \) -prune \
  -o $@ -print
```

`-mindepth 1` keeps the password-store root itself (which is named
`.password-store`) from being pruned; `-name '.*' -prune` then excludes every
hidden entry below it. Upstream only prunes `.git` and `.gpg-id`.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).

## Uninstall

```zsh
rm ~/.zsh-completions/_pass
exec zsh
```

## Requirements

zsh 5.8 or newer.
