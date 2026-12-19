On macOS, `rbw` can unlock the vault with Touch ID once the master password has
unlocked it in the current agent process:

```sh
rbw config set touch_id_unlock true
```

The first unlock after enabling the setting, rebooting, or running `rbw
stop-agent` still asks for the master password. For the rest of that agent
process, the lock timeout and `rbw lock` discard the decrypted vault keys, and
the next unlock can use Touch ID. `rbw purge`, a logout notification from the
server, or a change to the account's protected vault key also ends the Touch ID
session.

`rbw unlock --touch-id` unlocks with Touch ID only, and fails instead of
asking for the master password when Touch ID can't unlock the vault, or when
you cancel it. `rbw status --json` says in `touchId` whether it can unlock
now.

## How it works

On the first unlock, the agent generates a private key in the Secure Enclave.
The key can't be exported, and using it requires Touch ID. The agent wraps the
vault key with it and keeps both only in memory, for the lifetime of
`rbw-agent`. `rbw` writes no master password or extra key material to disk.

Entries set to require a master password reprompt still ask for the master
password.

## SSH signatures

The SSH agent can also ask for Touch ID before every signature. See
[[SSH agent|SSH-agent#approving-ssh-signatures]].
