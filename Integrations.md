## Helper scripts

The [`bin/`](https://github.com/TimotheFCN/rbw-ng/tree/main/bin) directory of
the repository has small scripts built on `rbw`. The packages don't install
them, so copy the ones you want onto your `PATH`.

* `git-credential-rbw` is a Git credential helper that looks up the host of
  the remote in your vault. Enable it with `git config --global
  credential.helper rbw`.
* `rbw-fzf` picks an entry with [fzf](https://github.com/junegunn/fzf) and
  prints its password. It needs Perl's JSON::PP module, which Fedora and
  RHEL package as `perl-JSON-PP`.
* `rbw-rofi` picks an entry with [rofi](https://github.com/davatorium/rofi)
  and copies its password with `xclip`.
* `rbw-pinentry-keyring` is a pinentry that stores the master password in your
  desktop keyring, so unlocking doesn't prompt. `rbw-pinentry-keyring --clear`
  forgets it.
* `pass-import` copies every entry of a
  [pass](https://www.passwordstore.org/) store into your vault.

## Driving rbw from other programs

Programs can drive `rbw` without a terminal, the way they would drive
Bitwarden's official CLI.
[docs/scripting.md](https://github.com/TimotheFCN/rbw-ng/blob/main/docs/scripting.md)
describes the commands, the JSON they print and the error codes. In short:

* `rbw login --password-stdin` and `rbw unlock --password-stdin` take the
  master password on stdin. With `--session`, they print a session key that
  unlocks the vault again through `RBW_SESSION`, even after the agent
  restarted.
* `RBW_NONINTERACTIVE=1` makes `rbw` fail with an error instead of opening
  pinentry, and `RBW_ERROR_FORMAT=json` prints errors as JSON, with a code
  that stays the same from one release to the next.
* `RBW_UNLOCK=device` unlocks a locked vault with an approval from another
  device, see [[Usage|Usage#unlocking-with-another-device]].
* `rbw status --json` says whether the account is logged in and unlocked,
  when the vault last synced, and why the last sync failed (`syncError`).
  `rbw profiles --json --status` says it for every profile.
* `rbw item` reads and saves entries as JSON in Bitwarden's item format, by
  id. `rbw folder list` and `create`, `rbw organization list` and
  `rbw collection list` do the same for folders, organizations and
  collections, and `rbw icon HOST` prints a website's icon from the server's
  icon service.

Give your program a profile of its own (`RBW_PROFILE=myapp`), so that it
never shares, or logs out, the account someone uses in a terminal.

A command that fails exits with status 1. Wrong arguments exit with status 2,
or 1 with `RBW_ERROR_FORMAT=json`. Status 3 means the server accepted a
write but what `rbw` did locally afterwards failed: run `rbw sync` instead of
trying the write again.

### Values the agent can't place

The agent decrypts only the values of the vault as it last synced it. A
command fails with `stale_value` when it asks for anything else, most often
because the program read the local copy of the vault just before a sync
changed the entry; reading it again gives the current value. Commands that
only read (`get`, `list`, `search`, `code`, `history`, `item get`,
`item list`, `item code` and the `list` commands of folders, organizations
and collections) do that by themselves once, after a sync, so they fail with
`stale_value` only when that fails too. Other commands fail with it before
they change anything: run them again. An edit of an entry that a sync
changed while it ran fails with `conflict` instead. No master password opens
such a value.

## Related projects

* [Fastwarden](https://github.com/TimotheFCN/rbw-desktop): a desktop app for
  macOS and Linux built on rbw-ng. It comes with its own `rbw` and
  `rbw-agent`.
* [rofi-rbw](https://github.com/fdw/rofi-rbw): a rofi frontend for Bitwarden.
* [bw-ssh](https://framagit.org/Glandos/bw-ssh/): manage SSH key passphrases
  in Bitwarden.
* [rbw-menu](https://github.com/rbuchberger/rbw-menu): a small menu picker for
  `rbw`.
* [ulauncher-rbw](https://0xacab.org/varac-projects/ulauncher-rbw): a
  [Ulauncher](https://ulauncher.io/) extension.
* [fuzzel-rbw](https://github.com/sammhansen/fuzzel-rbw): a fuzzel frontend
  for Bitwarden.

The others were written for `rbw` and work with `rbw-ng` unchanged.
