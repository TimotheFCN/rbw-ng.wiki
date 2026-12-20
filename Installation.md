Every package installs two commands, `rbw` and `rbw-agent`, plus shell
completions for bash, zsh and fish where the package manager supports them.

## Homebrew (macOS and Linux)

```sh
brew install timothefcn/tap/rbw-ng
```

The formula installs the prebuilt binaries from the GitHub release. It
conflicts with Homebrew's own `rbw` formula, so run `brew uninstall rbw` first
if you have it. On macOS these binaries support [security
keys](#security-keys); on Linux they don't.

## Arch Linux

There is no AUR package yet. Until there is, use the Linux archive from the
[releases page](#prebuilt-archives), which runs on any distribution, or
[Cargo](#cargo).

## Debian and Ubuntu

Each [release](https://github.com/TimotheFCN/rbw-ng/releases/latest) has
`.deb` packages for amd64 and arm64. Download the one for your machine, then:

```sh
sudo apt install ./rbw-ng_*.deb
```

The package replaces a Debian `rbw` package if one is installed, and pulls in a
pinentry.

## Cargo

With Rust 1.88 or newer:

```sh
cargo install --locked rbw-ng
```

[`cargo binstall`](https://github.com/cargo-bins/cargo-binstall) downloads the
prebuilt binaries instead of compiling:

```sh
cargo binstall rbw-ng
```

If you installed `rbw` with Cargo before, remove it with `cargo uninstall rbw`
first. Cargo refuses to install binaries that another crate owns.

To log in with a [security key](#security-keys), add `--features fido2`.

## Prebuilt archives

The [releases page](https://github.com/TimotheFCN/rbw-ng/releases) has a
`.tar.gz` archive per platform:

* `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl`, statically
  linked, for any Linux distribution.
* `x86_64-apple-darwin` and `aarch64-apple-darwin` for macOS 12 or later.

Each archive holds `rbw`, `rbw-agent`, the completions in `completion/`, the
README, the changelog and the license. Each file has a `.sha256` file next to
it. Copy the two binaries somewhere on your `PATH`.

## From source

```sh
git clone https://github.com/TimotheFCN/rbw-ng
cd rbw-ng
cargo install --locked --path .
```

Building without the default `clipboard` feature drops `rbw get --clipboard`
and its dependencies:

```sh
cargo install --locked --path . --no-default-features
```

Completions come from `rbw gen-completions bash`, `zsh`, `fish`,
`powershell`, `elvish`, `nushell` or `fig`.

## Security keys

Logging in with a security key (FIDO2, or U2F for older keys) as the second
step needs the `fido2` feature. The macOS archives, and so Homebrew on macOS,
have it. The Linux archives, the `.deb` packages and Homebrew on Linux don't:
they are linked statically, and the feature needs the system's libudev. On
Linux, build it with Cargo, with `pkg-config` and libudev's headers
(`libudev-dev` on Debian and Ubuntu) installed:

```sh
cargo install --locked rbw-ng --features fido2
```

From a checkout, that is `cargo install --locked --path . --features fido2`.
See [[Servers and login|Servers-and-login#security-keys]] for how the login
goes.

## Pinentry

`rbw` asks for the master password, and for two-factor codes, through a
[pinentry](https://www.gnupg.org/related_software/pinentry/) program. Most
Linux desktops ship one, usually as part of GnuPG. Set another one with
`rbw config set pinentry <program>`.

On macOS, install `pinentry-mac`:

```sh
brew install pinentry-mac
rbw config set pinentry pinentry-mac
```

## Upgrading to 1.22

Scripts may notice these changes:

* `rbw list`, `rbw search` and lookups by name or address leave archived
  entries out. `--archived` lists them, and an archived entry is still read
  by its id.
* `rbw get` and `rbw code` fail when the value they were asked for can't be
  decrypted. They used to print nothing, or an empty line, and exit with
  status 0.
* A lookup by name fails as ambiguous when several entries have exactly that
  name and the username or folder doesn't tell them apart. It used to go on
  to entries whose name only contains it.
* `rbw edit` saves nothing when the text comes back unchanged, and keeps the
  lines of the notes that start with `#`. Only the help text that `rbw`
  itself adds to the editor is removed.
* `rbw status` adds a line on stderr when the last sync failed. Its stdout
  is unchanged.

## Upgrading to 1.21

rbw-ng 1.21 keeps the agent's MAC of the whole local copy of the vault,
which earlier versions didn't write. The first agent after the upgrade syncs
before it decrypts anything, so it has to reach the server once: offline,
commands that read the vault fail until a sync succeeds.

With an account that uses Bitwarden's newer encryption, update every copy of
`rbw` that reads it, since 1.20 and earlier can't read the entries that 1.21
saves (see [[Servers and login|Servers-and-login#bitwardens-newer-account-encryption]]).

## Switching from rbw

Uninstall `rbw` with the package manager that installed it, install `rbw-ng`,
then stop the old agent so the new one starts on the next command:

```sh
rbw stop-agent
rbw unlocked || rbw unlock
```

The configuration, the local copy of the vault and the device registration
carry over. To go back, reinstall `rbw` and run `rbw stop-agent` again.
