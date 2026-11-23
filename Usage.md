## Logging in and unlocking

Commands log in and unlock on their own when they need to. `rbw ls` unlocks
the local database before listing entries, but doesn't log in to the server.
`rbw sync` logs in before downloading the database, but doesn't unlock it.
`rbw add` does both.

Running `rbw login` when you are already logged in does nothing, and the same
goes for `rbw unlock`. To lock the database, run `rbw lock` or `rbw
stop-agent`. To log out and delete the local copy of the vault, run `rbw
purge`.

`rbw unlocked` exits with status 0 when the database is unlocked, which helps
in scripts.

The agent syncs every `sync_interval` seconds, and right away when the server
sends a change notification. `rbw sync` syncs now.

## Reading entries

```sh
rbw get github                  # the password
rbw get github alice            # the entry for user alice, when several match
rbw get github --full           # password, username, URIs, notes and fields
rbw get github --field username
rbw get github --list-fields    # the field names --field accepts
rbw get github --raw            # the whole entry as JSON
rbw get github --clipboard      # copy instead of printing
```

The name to look up can be the entry's name, its UUID, or a URL, which matches
entries with that website. `--folder` limits the lookup to one folder, and
`--ignorecase` ignores case in the name.

`--field` reads the built-in fields (`username`, `password`, `totp`, `notes`,
`uris` and the fields of cards and identities) and custom fields. For an SSH
key entry, `--field` reads the public key, private key or fingerprint.

`rbw history github` prints the entry's password history.

## TOTP codes

```sh
rbw code github
rbw code github --clipboard
```

`rbw totp` is an alias. Steam Guard secrets (`steam://` URIs) produce Steam
codes.

## Listing and searching

```sh
rbw ls
rbw ls --fields name,user,folder
rbw search mail --fields id,name,user
```

Both take `--raw` for JSON output. `rbw search` matches the term, ignoring
case, against names, usernames, URIs, notes and custom field values.
`--folder` limits it to one folder.

## Generating passwords

```sh
rbw generate 24                 # 24 characters
rbw generate 24 --no-symbols
rbw generate 6 --diceware       # six words from the EFF word list
rbw generate 24 example alice   # also save it as a new entry
```

`--nonconfusables` leaves out characters that look alike, for passwords you
will type or write down. `--only-numbers` makes a PIN.

## Removing entries

```sh
rbw remove github
```

`rbw rm` is an alias.

## Shell completion

The packages install completions for bash, zsh and fish. For other setups,
generate them with `rbw gen-completions <shell>`, for example:

```sh
rbw gen-completions zsh > ~/.zfunc/_rbw
```
