## Adding entries

`rbw add <name> [user]` creates a login. It opens your editor (`$VISUAL` or
`$EDITOR`) for the password, on the first line, and notes, on the rest. When
stdin isn't a terminal, it reads them from stdin instead.

```sh
rbw add github alice --uri https://github.com --folder dev
printf 'hunter2\n' | rbw add example
```

`--uri` can be repeated. With `--secure-note`, `rbw add` creates a secure note
instead, and the editor contents or stdin become the note. A secure note has
no username or URIs, so `--secure-note` can't be combined with them.

`--field NAME=VALUE` adds a text custom field and `--hidden-field NAME=VALUE` a
hidden one. Both can be repeated. The name ends at the first `=`, so values
can contain `=`, and each name can only be given once.

Values given as arguments end up in your shell history and, while `rbw` runs,
other users of the machine can see them through `ps`. For secrets, create the
entry first and then add the field with `rbw edit --field`, which reads the
value from the editor or stdin:

```sh
rbw add example
rbw edit example --field api_token --create   # opens the editor
printf '%s' "$TOKEN" | rbw edit example --field api_token --create
```

`rbw generate <length> <name> [user]` creates a login with a generated
password, see [[Usage#generating-passwords]].

## Editing entries

`rbw edit <name>` opens the editor with the password and notes of a login, or
the notes of a secure note.

`rbw edit <name> --field <field>` changes one field instead:

* `name` or `notes`, for any entry.
* `username`, `password`, `totp` or `uris` (one per line), for a login.
* A custom field of any entry except an SSH key.

`rbw` finds a custom field by its exact name, or else by a name that differs
only in case. The built-in names take precedence, as with `rbw get --field`.
When stdin is a terminal, the editor opens with the current value. Otherwise
`rbw` reads the value from stdin as is, minus one trailing newline. `--create`
adds the custom field as a hidden field if the entry doesn't have it. Boolean
fields take `true` or `false`, and linked fields can't be edited.

```sh
rbw edit github --field username
printf 'new-secret' | rbw edit github --field password
```

Changing a password moves the old one to the password history (`rbw
history`). Before saving an edit, `rbw` fetches the entry from the server and
keeps what it doesn't manage itself, such as the favorite and master password
reprompt settings, passkeys and URI checksums. `rbw edit` syncs before opening
the editor, so it starts from the entry's current version.

## Removing entries

```sh
rbw remove github
```
