`rbw-agent` includes an SSH agent that signs with the SSH keys stored in your
vault as SSH key items. The private keys never leave the agent.

## Setup

The SSH agent runs while `rbw-agent` runs. Start it by unlocking, then point
your SSH client at its socket:

```sh
rbw unlock
export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/rbw/ssh-agent-socket"
ssh-add -l   # lists the keys in your vault
```

With a profile, the socket is at
`$XDG_RUNTIME_DIR/rbw-<profile>/ssh-agent-socket`.

macOS has no `XDG_RUNTIME_DIR`, so the socket is in the per-user temporary
directory instead:

```sh
export SSH_AUTH_SOCK="${TMPDIR%/}/rbw-$(id -u)/ssh-agent-socket"
```

Put the `export` line in your shell's startup file. When the vault is locked,
the first signature asks for the master password.

## Approving SSH signatures

The SSH agent can ask before every signature, so a program that reaches the
agent socket, or a forwarded agent on another machine, can't use your keys
without you noticing:

```sh
rbw config set ssh_confirm true
```

The prompt names the key, after its entry in the vault, and the program asking
for it, for example "Allow ssh (pid 4242), started by git to sign with the SSH
key "github"?". The program name comes from the process itself, which can call
itself anything, so take it as a hint rather than proof.

On macOS, Touch ID, a paired Apple Watch or the login password approves the
signature, so this also works with the lid closed. Elsewhere, the configured
`pinentry` shows an Allow/Deny dialog on the display of the last `rbw`
command. It needs a graphical pinentry. The dialog is never shown in a
terminal, where an Enter typed for the shell could approve it, so with a
terminal-only pinentry such as `pinentry-curses` every signature is refused.
The dialog is dismissed after `pinentry_timeout` seconds, or 120 seconds when
that is `0`, so one unanswered request can't hold up the ones after it.

Only an explicit approval signs. Denying, closing the dialog, a timeout, or a
pinentry that can't be shown refuse the signature, and the SSH client reports
that the agent refused. Requests that arrive while a prompt is open wait for
it, one prompt at a time. With a locked database, the first signature asks
twice: once to unlock the database and once to approve the signature.
