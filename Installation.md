Every package installs two commands, `rbw` and `rbw-agent`, plus shell
completions for bash, zsh and fish where the package manager supports them.

## Homebrew (macOS and Linux)

```sh
brew install timothefcn/tap/rbw-ng
```

The formula installs the prebuilt binaries from the GitHub release. It
conflicts with Homebrew's own `rbw` formula, so run `brew uninstall rbw` first
if you have it.

## Arch Linux

The [`rbw-ng-bin`](https://aur.archlinux.org/packages/rbw-ng-bin) AUR package
installs the prebuilt binaries for x86_64 and aarch64:

```sh
yay -S rbw-ng-bin
```

It provides `rbw`, so packages that depend on `rbw`, such as `rofi-rbw`, accept
it.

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

## Prebuilt archives

The [releases page](https://github.com/TimotheFCN/rbw-ng/releases) has a
`.tar.gz` archive per platform:

* `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl`, statically
  linked, for any Linux distribution.
* `x86_64-apple-darwin` and `aarch64-apple-darwin` for macOS.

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

Completions come from `rbw gen-completions bash`, `zsh`, `fish`, `elvish`,
`nushell` or `fig`.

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

## Switching from rbw

Uninstall `rbw` with the package manager that installed it, install `rbw-ng`,
then stop the old agent so the new one starts on the next command:

```sh
rbw stop-agent
rbw unlocked || rbw unlock
```

The configuration, the local copy of the vault and the device registration
carry over. To go back, reinstall `rbw` and run `rbw stop-agent` again.
