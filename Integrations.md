## Helper scripts

The [`bin/`](https://github.com/TimotheFCN/rbw-ng/tree/main/bin) directory of
the repository has small scripts built on `rbw`. The packages don't install
them, so copy the ones you want onto your `PATH`.

* `git-credential-rbw` is a Git credential helper that looks up the host of
  the remote in your vault. Enable it with `git config --global
  credential.helper rbw`.
* `rbw-fzf` picks an entry with [fzf](https://github.com/junegunn/fzf) and
  prints its password.
* `rbw-rofi` picks an entry with [rofi](https://github.com/davatorium/rofi)
  and copies its password with `xclip`.
* `rbw-pinentry-keyring` is a pinentry that stores the master password in your
  desktop keyring, so unlocking doesn't prompt. `rbw-pinentry-keyring --clear`
  forgets it.
* `pass-import` copies every entry of a
  [pass](https://www.passwordstore.org/) store into your vault.

## Related projects

* [rofi-rbw](https://github.com/fdw/rofi-rbw): a rofi frontend for Bitwarden.
* [bw-ssh](https://framagit.org/Glandos/bw-ssh/): manage SSH key passphrases
  in Bitwarden.
* [rbw-menu](https://github.com/rbuchberger/rbw-menu): a small menu picker for
  `rbw`.
* [ulauncher-rbw](https://0xacab.org/varac-projects/ulauncher-rbw): a
  [Ulauncher](https://ulauncher.io/) extension.
* [fuzzel-rbw](https://github.com/sammhansen/fuzzel-rbw): a fuzzel frontend
  for Bitwarden.

These were written for `rbw` and work with `rbw-ng` unchanged.
