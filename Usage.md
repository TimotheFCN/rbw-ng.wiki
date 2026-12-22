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
in scripts. `rbw status` prints `unauthenticated`, `locked` or `unlocked`,
and `rbw status --json` also says when the vault last synced. When the last
sync failed, `rbw status` says why on stderr, and the JSON has it as
`syncError`.

The agent syncs every `sync_interval` seconds, and right away when the server
sends a change notification. `rbw sync` syncs now.

## Unlocking with another device

A profile that is logged in can unlock by approving a request in another
Bitwarden app, such as the mobile app, instead of typing the master password:

```sh
rbw unlock --device
```

`rbw` prints a fingerprint phrase on stderr and waits for the approval.
Compare it with the phrase the other device shows before you approve: anyone
who knows the account's email address can send such a request, and approving
it gives the requester the key to your vault. If you can't see the
fingerprint where the request came from, deny it.

No pinentry or terminal prompt is needed, so this works on a headless
machine. The command refreshes an expired login, but it can't log in from
scratch: log in and sync once first. It waits up to 15 minutes and checks for
the approval every 20 seconds, which `device_approval_poll_interval` changes
(see [[Configuration]]). Commands that wait at once share one request, and
unlocking with the master password meanwhile lets them all go on. To cancel,
stop every waiting `rbw unlock --device`, or run `rbw lock`. Entries that ask
for the master password again still ask for it.

With Vaultwarden, the approving app is notified of the request only when the
server has Bitwarden's push relay set up. Where the app supports it, you can
also open pending requests in it yourself.

`RBW_UNLOCK=device` does the same for any command that finds the vault
locked, for programs that run one command and can't show pinentry:

```sh
RBW_UNLOCK=device rbw get github
```

The fingerprint and progress go to stderr, so stdout holds only the value.
`RBW_SESSION` still comes first, and the command waits for the approval even
with `RBW_NONINTERACTIVE` set. See [Unlocking any command with device
approval](https://github.com/TimotheFCN/rbw-ng/blob/main/docs/scripting.md#unlocking-any-command-with-device-approval)
in docs/scripting.md for the details and the error codes.

The SSH agent can wait for a device approval too, see
[[SSH agent|SSH-agent#unlocking-with-another-device]].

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
entries with that website. `--folder` limits the lookup to one folder,
`--org` and `--collection` to an organization or a collection (see
[below](#organizations-and-collections)), and `--ignorecase` ignores case in
the name.

A name finds the entry with exactly that name, and otherwise the one whose
name contains it. When several entries match, `rbw` takes the one without a
username, or the one in no folder, if you gave neither; otherwise it lists
them and does nothing: add the username or `--folder`, or give the entry's
id. It never picks an entry with a longer name while the entries with the
exact name are ambiguous. Archived entries are found by their id only.

Entries shared through an organization are never picked that way, since
another member who can write to a collection you read chooses their names
and usernames, and a shared entry is in no folder until you file it. When
one of them is among several matches, or is the only entry with the exact
name while one of your own matches what you typed in part, `rbw` lists them
all, each with its id and its organization (or `personal`), and does
nothing: type the whole name, add the username, `--folder`, `--org` or
`--collection`, or give the id. Before 1.22.1, `rbw get GitHub` could print
the password of a shared `GitHub` entry without a username instead of yours,
and `rbw edit GitHub` save your new password in it.

When a value that the command prints can't be decrypted, the command fails
instead of printing an empty line.

`--field` reads the built-in fields (`username`, `password`, `totp`, `notes`,
`uris` and the fields of cards and identities) and custom fields. For an SSH
key entry, `--field` reads the public key, private key or fingerprint.

`rbw history github` prints the entry's password history.

### Entries that ask for the master password again

For an entry set to ask for the master password again (Bitwarden's master
password re-prompt), `rbw get` (with `--field`, `--full`, `--raw` or
`--clipboard` too), `rbw code` and `rbw history` ask for the master password
through pinentry before they print anything. So do `rbw edit` and
`rbw remove`. The entry then stays open until it goes unread for two
minutes, or the vault locks, so reading several of its values asks once.

`rbw get --field` still reads what lists show without asking: a login's
`username` and `uris`, a card's `brand`, an identity's `name`, an SSH key's
`public_key` and `fingerprint`. `rbw search` and `rbw get NAME` don't look
into the notes and custom fields of such an entry.

With `RBW_NONINTERACTIVE` set, these commands print nothing and fail with the
error code `reprompt_required` instead of asking (see
[docs/scripting.md](https://github.com/TimotheFCN/rbw-ng/blob/main/docs/scripting.md#entries-that-ask-for-the-master-password-again)).

## Attachments

```sh
rbw attachment list github
rbw attachment get github --name codes.pdf --output codes.pdf
rbw attachment add github --file codes.pdf
rbw attachment remove github --name codes.pdf
```

These find the entry as `rbw get` does, with the same options. `--name` takes
the attachment's name or, when several share it, its id.

A download is written once the whole file has arrived and is checked. A file
that is already there isn't replaced without `--force`, and `--stdout` writes
to stdout instead of a file. Attachments of an entry that asks for the master
password again ask for it too. An old attachment without a key of its own has
to be upgraded in the web vault first ("Fix encryption").

Adding an attachment never replaces another of the same name. Removing one is
final: attachments don't go to the trash.

On bitwarden.com, attachments need a premium account.

Programs use `rbw item attachment`, which takes ids: see
[docs/scripting.md](https://github.com/TimotheFCN/rbw-ng/blob/main/docs/scripting.md#attachments).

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
rbw ls --has-totp               # the logins with an authenticator key
rbw ls --archived               # the archived entries
```

`--fields` takes `id`, `name`, `user`, `folder`, `org` and `collection`, and
for `rbw ls` also `type`. Both take `--raw` for JSON output. `rbw search`
matches the term, ignoring case, against names, usernames, URIs, notes and
custom field values. `--folder`, `--org` and `--collection` limit it to one
folder, organization or collection.

Both leave archived entries out, as the official clients do; `--archived`
lists them instead. `--has-totp` keeps the logins that `rbw code` works for.

## Organizations and collections

Entries shared with you through an organization are read like your own.
These show where an entry belongs:

```sh
rbw ls --fields name,org,collection
rbw get vpn --raw                 # JSON, with "org" and "collections"
```

An entry's collections are separated by commas. A collection whose name
can't be decrypted shows as its id.

`--org` and `--collection` find entries in one organization or collection,
which tells apart entries of the same name. `rbw get`, `code`, `edit`,
`remove`, `history` and `search` take them:

```sh
rbw get vpn --org Acme
rbw get vpn --collection Infrastructure
rbw search db --org Acme --collection Infrastructure
```

Both take a name or an id. A name that two organizations or collections
share finds the entries of both. When that is more than one entry, `rbw`
fails and lists them, as for any ambiguous name, and their ids tell them
apart.

`rbw organization list` and `rbw collection list` print the organizations
and collections as JSON, each collection with what the account may do with
its entries (`readOnly`, `hidePasswords` and `manage`).

To create entries in an organization or move them between collections, see
[[Adding and editing entries|Adding-and-editing-entries#organizations-and-collections]].

## Output in a terminal

The vault's text can hold characters that a terminal acts on, such as an
escape sequence that another member of an organization wrote into a shared
entry. When `rbw` prints to a terminal, it prints `?` in place of control
characters, and of invisible and bidirectional characters that make text
read as something else, in names, usernames, folders, URIs, notes, field
names and error messages. A value that holds one line, such as a username, a
URI or a custom field, also can't print a line break that would make it pass
for another field. When a value on the screen lost characters this way,
`rbw` says so on stderr, since copying it from the screen would give
something else.

Output to a pipe or a file, `--raw`, `--clipboard` and `rbw item`'s JSON keep
the exact bytes, with one exception: where each line is an entry or a value,
as in `rbw list`, `rbw search`, `rbw history` and `rbw get --field uris`, a
line break or a tab inside a field is `?` in a pipe too, so that a name can't
pass for another entry. JSON has the exact text.

## Generating passwords

```sh
rbw generate 24                 # 24 characters
rbw generate 24 --no-symbols
rbw generate 24 --each-class    # at least one character of each class
rbw generate 6 --diceware       # six words from the EFF word list
rbw generate 6 --diceware --separator - --capitalize --include-number
rbw generate 24 example alice   # also save it as a new entry
```

A password draws from upper-case letters, lower-case letters, digits and
symbols. `--no-uppercase`, `--no-lowercase`, `--no-numbers` and
`--no-symbols` each leave one class out, and combine. `--each-class` makes
the password hold at least one character of each class it is made of.
`--nonconfusables` leaves out characters that look alike, for passwords you
will type or write down. `--only-numbers` makes a PIN.

With `--diceware`, `--separator` puts other text between the words instead
of a space, `--capitalize` begins each word with an upper-case letter, and
`--include-number` puts a digit after one of the words.

With a name, `rbw generate` prints the password once the server has saved
the entry, so a password that wasn't saved is never shown.

## Removing entries

```sh
rbw remove github
```

`rbw rm` is an alias. `rbw remove` deletes the entry for good. `rbw item
delete ID` moves an entry to the trash instead, where the official clients
can restore it.

## Shell completion

The packages install completions for bash, zsh and fish. For other setups,
generate them with `rbw gen-completions <shell>`, for example:

```sh
rbw gen-completions zsh > ~/.zfunc/_rbw
```

## Man pages

The packages and the release archives come with man pages: `man rbw`, a page
for each command (`man rbw-get`, `man rbw-item-get`) and `man rbw-agent`.
They say what `--help` says. After `cargo install` or `cargo binstall`, write
them where `man` finds them:

```sh
rbw gen-man ~/.cargo/share/man/man1
```
