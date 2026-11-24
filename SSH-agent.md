`rbw-agent` includes an SSH agent that signs with the SSH keys stored in your
vault as SSH key items. The private keys never leave the agent.

## Setup

On macOS and on Linux with systemd, one command runs `rbw-agent` as a login
service, so that it serves SSH for terminals and graphical apps alike:

```sh
rbw ssh-agent install
```

The service manager (launchd or systemd) now holds the agent's sockets and
starts `rbw-agent` when a program connects to one of them. `rbw` uses the
same agent. `rbw stop-agent` stops it until the next connection, which starts
it again, with the newly installed version after an upgrade.

* **macOS**: a launchd job, `io.github.timothefcn.rbw-ng.rbw-agent`, in
  `~/Library/LaunchAgents`. launchd holds the SSH socket at
  `~/Library/Application Support/rbw/ssh-agent-socket`. Apple's own
  `ssh-agent` keeps `SSH_AUTH_SOCK`, so both agents stay usable, and you
  choose which hosts use the vault's keys in `~/.ssh/config`:

  ```
  Host *
      IdentityAgent "~/Library/Application Support/rbw/ssh-agent-socket"
  ```

  `rbw ssh-agent install` prints a command that adds these lines, or tells
  you which line to replace if `~/.ssh/config` already sets an agent for
  every host. SSH uses the first `IdentityAgent` that matches a host, so a
  `Host` entry above that one can keep Apple's agent with
  `IdentityAgent SSH_AUTH_SOCK`,
  or put the line only in the `Host` entries that need the vault's keys.
  `git`, `scp`, `rsync` and graphical apps that run `ssh` all read this
  file. Tools that only read `SSH_AUTH_SOCK`, such as `ssh-add` and git's
  SSH commit signing, use `rbw-agent` from a shell with this in its profile:

  ```sh
  export SSH_AUTH_SOCK="$(rbw ssh-agent socket)"
  ```

  The agent's output goes to `agent.out` and `agent.err` in
  `~/Library/Application Support/rbw`.
* **Linux**: the systemd user units `rbw-agent.socket`,
  `rbw-agent-ssh.socket` and `rbw-agent.service`, in
  `~/.config/systemd/user`, and `~/.config/environment.d/90-rbw-agent.conf`,
  which sets `SSH_AUTH_SOCK` for graphical sessions. Logins that don't read
  `environment.d`, such as SSH and the console, need this in the shell
  profile:

  ```sh
  export SSH_AUTH_SOCK="$(rbw ssh-agent socket)"
  ```

  Log out and back in after installing: programs started before then keep
  the `SSH_AUTH_SOCK` they have. Nothing runs until a program connects. The
  agent's output goes to the journal: `journalctl --user -u rbw-agent`.

`rbw ssh-agent status` shows whether the service is installed, whether the
agent runs, which agent SSH uses for hosts without settings of their own (as
`ssh -G` reports it), and whether `SSH_AUTH_SOCK` in your shell reaches it. On Linux, if another agent, such as
GNOME Keyring's, sets `SSH_AUTH_SOCK` at login, turn it off there.

The service runs the `rbw-agent` found in `PATH` when you install it, with that
`PATH`, so that it finds `pinentry` the way it does when `rbw` starts it. Run
`rbw ssh-agent install` again after changing either. An SSH request that
finds the vault locked asks for the master password through `pinentry`, with
no terminal to show it in, so use a graphical pinentry such as `pinentry-mac`.

`rbw ssh-agent uninstall` removes the service. On Linux, log out and back in
afterwards; on macOS, remove the `IdentityAgent` line.

With a profile (`RBW_PROFILE`), the service and its files carry the profile
name. On Linux only one profile at a time can be the session's SSH agent; on
macOS each profile's service has a socket of its own.

### Without a service

Elsewhere, or if you'd rather not install a service, the SSH agent runs while
`rbw-agent` runs. Start it by unlocking, then point your SSH client at its
socket:

```sh
rbw unlock
export SSH_AUTH_SOCK="$(rbw ssh-agent socket)"
ssh-add -l   # lists the keys in your vault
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
