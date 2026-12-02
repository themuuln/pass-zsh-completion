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

## Troubleshooting

1. Nothing completes for `pass`: confirm `_pass` is in a directory on `$fpath` and keeps that exact name — `print -l $fpath; ls -l ~/.zsh-completions/_pass`.
2. Extend `fpath` before calling `compinit`; a path appended afterwards is not scanned by the already-finished completion setup.
3. `whence -v _pass` should report an autoloaded function; `not found` means a missing `$fpath` entry, a wrong filename, or an unreadable file.
4. `print -r -- $_comps[pass]` should print `_pass`; an empty value means nothing registered a completion for the `pass` command.
5. Inspect the file that actually won with `print -r -- $functions_source[_pass]` (zsh 5.4+) after using completion once.
6. Several `_pass` copies are common (framework plugin, Homebrew `site-functions`, this repo); the first `$fpath` match wins, so list them all: `for d in $fpath; do [[ -f $d/_pass ]] && print $d; done`.
7. Put `~/.zsh-completions` before plugin paths, or disable a plugin's own `pass` completion, when an old copy keeps loading.
8. The first line must be exactly `#compdef pass`; leading whitespace, a BOM, or CRLF endings prevent registration.
9. If the file came through a Windows editor, strip carriage returns: `sed -i '' $'s/\r$//' ~/.zsh-completions/_pass`.
10. A stale dump hides edits: remove `~/.zcompdump*` (or `$ZDOTDIR/.zcompdump*`) and start a new shell.
11. `compinit` regenerates the dump only when the number of completion files changes; renaming a function or changing its `#compdef` line requires deleting the dump manually.
12. `compinit -C` skips the new-function check, so it can keep an old dump indefinitely; run plain `compinit` once after installing.
13. `compinit -D` turns dumping off; delete any old `.zcompdump` when switching configurations so a dump from another setup is not read.
14. Remove stale compiled copies too: `rm -f ~/.zsh-completions/_pass.zwc`; zsh loads a `.zwc` beside the function file in preference to the text.
15. `zsh -n ~/.zsh-completions/_pass` reports syntax errors that otherwise surface only as a broken TAB.
16. Reload without opening a new terminal: `unfunction _pass; autoload -Uz _pass; compdef _pass pass` (then clear the dump if the bug persists).
17. `autoload -Uz _pass` alone does not hook the completion system; pair it with `compdef _pass pass` or rely on `#compdef`.
18. `compdef` is defined by `compinit`; calling it earlier in `~/.zshrc` fails with `command not found`.
19. Test against a clean configuration: start `zsh -f`, then `fpath=(~/.zsh-completions $fpath); autoload -Uz compinit; compinit`, and press TAB interactively.
20. `compinit` complaints about insecure directories are found with `compaudit`; fix ownership and group/world write bits (`chmod go-w`) instead of bypassing the check.
21. `compinit -u` accepts insecure files and `-i` silently ignores them; neither repairs a completion that is simply not on `$fpath`.
22. On macOS, `/bin/zsh` and a Homebrew zsh use separate startup files and dumps; fix the one you are actually running (`print $ZSH_VERSION`, `ps -p $$`).
23. If `pass` is an alias or a wrapper with another name, register the visible name: `compdef _pass mypass`.
24. With multiple stores, define a wrapper command and style it: `compdef _pass workpass` plus `zstyle ':completion::complete:workpass::' prefix "$HOME/work/pass"`; a style for `pass` does not apply to `workpass`.
25. A `prefix` style must be an absolute path; check what is used with `print -r -- ${PASSWORD_STORE_DIR:-$HOME/.password-store}` and the matching zstyle.
26. Quote the store path in `~/.zshrc` and in the zstyle when it contains spaces; `fpath=("$HOME/.zsh-completions" $fpath)` avoids word splitting.
27. A trailing slash in the store prefix is handled, but a `#` in the path breaks the `sed` stripping expression; avoid such paths or change the delimiter.
28. Symlinked stores are followed (`find -L`); a broken link or unreadable target yields an empty list rather than an error.
29. `find` errors are thrown away with `2>/dev/null`; reproduce the command manually against the prefix to surface permission and path problems.
30. The root store directory is kept only because of `-mindepth 1`; removing that flag prunes `.password-store` itself and makes every list empty.
31. Hidden names are intentionally invisible: `-name '.*' -prune` removes dot-directories and dot-files anywhere below the root.
32. `.git` and `.gpg-id` are pruned separately at every depth; that is why `pass show .git<TAB>` and similar never complete.
33. Visible backup names are not filtered; only dot-prefixed backups disappear. Rename noisy backups or extend the `find` expression.
34. `pass show` completes files only (`-type f`); directories are offered for `ls`, `edit`, `insert`, `generate`, `mv`, `cp`, and `rm`.
35. Unknown subcommands fall through the `show|*` case, so `pass foo <TAB>` completes password entries; this is upstream behavior, not a bug.
36. `pass git <TAB>` completes only the subcommands hard-coded in `_pass`; it does not delegate to zsh's git completion.
37. Extension commands (`pass otp`, `pass import`, …) fall through to entry completion; give them their own `#compdef` file if they need custom arguments.
38. If TAB does nothing at all, check the binding: `bindkey '^I'` should be `complete-word` (or `expand-or-complete`); custom keymaps need the binding too, e.g. `bindkey -M viins '^I' complete-word`.
39. Press `C-x h` (`_complete_help`) at the cursor to see the completion context, tags, and functions; no output for `pass` confirms it never registered.
40. Press `C-x ?` (`_complete_debug`) to capture an xtrace of one completion attempt; the command to view the trace is pushed onto the editor buffer stack.
41. `LISTMAX` controls the "do you wish to see all N possibilities?" prompt: set `LISTMAX=1000` (or higher) in `~/.zshrc` for large stores.
42. `LISTMAX=0` asks only when the listing would scroll and a negative value limits by screen lines; `zstyle ':completion:*' menu no` disables menu selection, while `menu select` enables it.
43. A slow TAB on a big store is `find` walking the whole tree on every attempt; avoid network-mounted stores and prune unrelated trees.
44. If it worked before an update, re-copy `_pass` from the repo, regenerate the dump, and `unfunction _pass` before retrying; local edits are the usual regression.
45. Still stuck: run the raw candidate command yourself — `find -L "$prefix" -mindepth 1 -name '.*' -prune -o \( -name .git -o -name .gpg-id \) -prune -o -type f -print` — and compare it with what TAB shows.
