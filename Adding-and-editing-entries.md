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

`rbw get <name> --list-editable-fields` lists the fields `--field` accepts
for an entry: the built-in ones for its type and its custom fields, without
linked fields, custom fields named like a built-in one, or names that two
custom fields share. For an entry that asks for the master password again,
the custom fields are listed only once the entry has been opened, so that
shell completion doesn't ask for the password.

`rbw edit` refuses empty piped input instead of clearing the password and
notes, as a closed stdin would. A single newline still means an empty
password.

Changing a password moves the old one to the password history (`rbw
history`). Before saving an edit, `rbw` fetches the entry from the server and
keeps what it doesn't manage itself, such as the favorite and master password
reprompt settings, passkeys and URI checksums. `rbw edit` syncs before opening
the editor, so it starts from the entry's current version.

An entry in a collection that the account can only read can't be edited or
removed: `rbw edit` and `rbw remove` say so before the editor opens.

### Changes made elsewhere

If another client saves a change to the entry while your editor is open,
`rbw edit` doesn't overwrite it. The server refuses the edit, and the editor
opens again with the text that wasn't saved (for `--field`, the field value)
and a line to delete: nothing is written unless you remove that line. If
the entry changes once more, nothing is saved. With piped input, the edit
fails instead, since the input can't be read again.

## Organizations and collections

`rbw add` and `rbw generate` create an entry in an organization with `--org`
and one `--collection` or more, each a name or an id:

```sh
rbw add vpn alice --org Acme --collection Infrastructure
rbw generate 24 db-admin --org Acme --collection Infrastructure --collection Ops
```

The entry is encrypted with the organization's key. It must go in one
collection at least, and `rbw` refuses a collection that the account can
only read, as well as a name that more than one organization, or more than
one collection of the organization, has; their ids tell them apart (see
`rbw organization list` and `rbw collection list`). An organization or
collection made since the last sync is known after `rbw sync`.

`rbw edit --set-collection` changes the collections of an entry in an
organization, and nothing else. Give it once for each collection the entry
is to be in:

```sh
rbw edit vpn --set-collection Infrastructure --set-collection Ops
```

The entry only goes in or leaves collections that the account can write in,
and stays in its read-only ones. If the entry's collections changed
elsewhere since the last sync, the change fails with a conflict: run
`rbw sync` and try again. `rbw item collections ID COLLECTION_ID...` does
the same by ids, for programs (see
[docs/scripting.md](https://github.com/TimotheFCN/rbw-ng/blob/main/docs/scripting.md#entries)).

Moving an entry into or out of an organization isn't supported yet.

## Removing entries

```sh
rbw remove github
```

`rbw remove` deletes the entry for good, while `rbw item delete ID` moves it
to the trash. See [[Usage|Usage#removing-entries]].
