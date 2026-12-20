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

## Keys

The agent serves the vault's SSH key entries: Ed25519, ECDSA (P-256, P-384,
P-521) and RSA keys. With RSA keys it signs with `rsa-sha2-256` or
`rsa-sha2-512`, not with the old SHA-1 `ssh-rsa`, which only servers older
than OpenSSH 7.2 ask for. Security keys (`sk-ssh-ed25519@openssh.com`,
`sk-ecdsa-sha2-nistp256@openssh.com`) are left out, since they sign on
their authenticator: `ssh` uses them from their key file. Archived entries
are left out too.

### Choosing the key for a host

`ssh` offers a server every key the agent has, in turn, and a server closes
the connection after a few that it doesn't know (`Too many authentication
failures`). With many keys in the vault, say which one a host gets: save the
public key in a file, and name it in `~/.ssh/config`. The private key stays
in the vault.

```sh
rbw get 'work key' --field public_key > ~/.ssh/work.pub
```

```
Host git.example.com
    IdentityFile ~/.ssh/work.pub
    IdentitiesOnly yes
```

## Approving SSH signatures

The SSH agent can ask before every signature, so a program that reaches the
agent socket, or a forwarded agent on another machine, can't use your keys
without you noticing:

```sh
rbw config set ssh_confirm true
```

The prompt says what the signature is for and which programs ask for it.
When git signs a commit on Linux, for example:

```
Allow these programs to sign for "git" with the SSH key "github"?
  ssh-keygen (pid 4242)
     └─ git (pid 4200)
(inside bash)
```

For a login, it says the user and the server's host key instead: `log in as
"git" with the SSH key "github" to the server whose host key is ...`. The key
is named after its entry in the vault. The first program is the one that
connected to the agent, and each line below names the program that started
the one above, up to the shell or terminal it runs in. A program is named by
what it was run as, plus the kernel's name for it when that differs, such as
`pi (node, pid 4300)`, so that a tool that runs on node or Python is named
after its script. These names come from the processes themselves, which can
call themselves anything, so take them as a hint rather than proof. They
can't add or hide lines of the prompt, though.

On macOS, Touch ID, a paired Apple Watch or the login password approves the
signature, so this also works with the lid closed. The dialog lists at most
five programs. Elsewhere, the configured `pinentry` shows an Allow/Deny
dialog on the display of the last `rbw` command, and the dialog goes away
when the program that asked hangs up. It needs a graphical pinentry. The
dialog is never shown in a terminal, where an Enter typed for the shell could
approve it, so with a terminal-only pinentry such as `pinentry-curses` every
signature is refused.
The dialog is dismissed after `pinentry_timeout` seconds, or 120 seconds when
that is `0`, so one unanswered request can't hold up the ones after it.

Only an explicit approval signs. Denying, closing the dialog, a timeout, or a
pinentry that can't be shown refuse the signature, and the SSH client reports
that the agent refused. Requests that arrive while a prompt is open wait for
it, one prompt at a time. With a locked database, the first signature asks
twice: once to unlock the database and once to approve the signature.

### Remembering approvals

By default, every signature asks. `ssh_confirm_ttl` lets an approval stand
for that many seconds, or until the vault locks, so that a program that
signs over and over, such as a rebase of signed commits or a tool that
pushes, is asked once:

```sh
rbw config set ssh_confirm_ttl 600
```

The prompt then asks to allow the programs "and any they start", and says
for how long. An approval holds only for:

* the same key;
* the same target. For a login, that is the user and the server's host key,
  on a connection that OpenSSH's `ssh` (8.9 or later) made and bound to that
  server. For `ssh-keygen -Y sign`, which is how git signs, it is the
  namespace, such as `git`;
* the programs the prompt listed, and any they start. The list stops below
  the nearest interactive shell, or below a terminal multiplexer, display
  server or compositor: a command run from one terminal is asked again in
  another, while a script or a tool that runs `git` through `bash -c` is
  asked once. It never includes another user's process. On macOS, where the
  prompt lists at most five programs, a longer chain is covered only as far
  as it is listed.

An agent forwarded with OpenSSH (`ssh -A`), and anything else the agent
can't tie to a target, is asked every time. A relay of the agent's socket,
such as socat, `ssh -R` onto it or a container's socket service, isn't known
to be forwarded: a login through one is kept only when the relay itself is
`ssh`. If the program that connected has exited by the time a signature
needs it, or its pid has gone to another program, the request counts as
coming from an unknown program and is never covered.

Changing `ssh_confirm_ttl` applies to a running agent without locking the
vault, and drops the approvals given so far.

## Unlocking with another device

An SSH request that finds the vault locked asks for the master password
through pinentry. With this setting, it waits for an approval from another
Bitwarden device instead, as `rbw unlock --device` does (see
[[Usage|Usage#unlocking-with-another-device]]), which also works on a
headless machine:

```sh
rbw config set ssh_unlock_with_device true
```

Listing keys or signing on a locked vault then starts a device approval
request, or waits for the one in flight, and goes on once it is approved. SSH
requests and `rbw unlock --device` that wait at once share one request, and
unlocking with the master password meanwhile lets them go on. On Linux, the
agent writes the fingerprint, and the programs that asked, to the terminal of
the program that connected, if it has one. The agent's log has them too.
Compare the fingerprint with the one on your other device before you
approve, and deny a request whose fingerprint you can't see.

A tool that runs git without a terminal can show the fingerprint to the
person approving:

```sh
rbw ssh-agent approval          # the fingerprint
rbw ssh-agent approval --json   # the fingerprint and the programs that asked
```

It waits up to a minute for an SSH request that waits for an approval, and
fails with the error code `ssh_approval_not_pending` when there is none. It
starts neither the agent nor a request. See [SSH agent and Git
signing](https://github.com/TimotheFCN/rbw-ng/blob/main/docs/scripting.md#ssh-agent-and-git-signing)
in docs/scripting.md for its output.

* A connection that OpenSSH forwarded (`ssh -A`) never starts a device
  approval, since a host you log in to could otherwise send approval
  requests to your phone. It gets the usual unlock prompt instead.
* A relay of the agent's socket (socat, `ssh -R` onto it, a container's
  socket service) looks like a local connection, so whoever can reach a
  relayed socket can start a request. Only turn this on for an
  agent socket you trust.
* After a denial or a timeout, SSH requests start no new approval for a
  minute and fail at once, so that a program that retries doesn't send your
  device one request after another. The same holds for 30 seconds after a
  request that showed its fingerprint stopped waiting.
* `sshd` closes a connection that hasn't logged in after its
  `LoginGraceTime`, two minutes by default. A login that waits longer for
  the approval fails even once the vault unlocks: run it again, or unlock
  first with `rbw unlock --device`.
* `ssh_confirm` still asks before each signature once the vault is
  unlocked.

`rbw config unset ssh_unlock_with_device` goes back to the master password
prompt.
