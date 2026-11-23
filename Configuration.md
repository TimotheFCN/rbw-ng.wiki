Set options with `rbw config`:

```sh
rbw config set email you@example.com
rbw config unset base_url   # back to the default
rbw config show             # print the whole configuration as JSON
```

The configuration is a JSON file at `~/.config/rbw/config.json` on Linux and
`~/Library/Application Support/rbw/config.json` on macOS. `rbw config` is the
safer way to change it, since it checks values before saving them. After
changing the file by hand, run `rbw stop-agent` so the agent reads it again.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `email` | | Email address of the account. Required. |
| `sso_id` | | SSO organization identifier. When set, `rbw login` signs in through your organization's SSO page. See [[Servers and login\|Servers-and-login]]. |
| `base_url` | `https://api.bitwarden.com/` | URL of the Bitwarden server. Set it for a self-hosted server or Vaultwarden. |
| `identity_url` | `<base_url>/identity`, or `https://identity.bitwarden.com/` | URL of the identity server. |
| `ui_url` | `https://vault.bitwarden.com/` | URL of the web vault, used for SSO login. |
| `notifications_url` | `<base_url>/notifications`, or `https://notifications.bitwarden.com/` | URL of the notifications server, which tells the agent when the vault changes. |
| `lock_timeout` | `3600` | Seconds the agent keeps the keys in memory before it locks the vault again. |
| `sync_interval` | `3600` | Seconds between automatic syncs while the agent runs. `0` turns automatic sync off. |
| `pinentry` | `pinentry` | The [pinentry](https://www.gnupg.org/related_software/pinentry/) program that asks for passwords and codes. |
| `pinentry_timeout` | `120` | Seconds an unanswered pinentry prompt stays open before it is dismissed. `0` waits forever. |
| `touch_id_unlock` | `false` | On macOS, unlock with Touch ID after the master password has unlocked the vault once. See [[Touch ID\|Touch-ID]]. |
| `ssh_confirm` | `false` | Ask before the SSH agent signs anything. See [[SSH agent\|SSH-agent]]. |
| `touch_id_ssh` | `false` | Deprecated name for `ssh_confirm`, from 1.17.0. A config file with it set to `true` keeps asking, now on every platform. `rbw config` keeps it equal to `ssh_confirm`, so going back to 1.17.0 keeps asking too. |
| `client_cert_path` | | Path to a PEM file holding a client certificate and its private key, for servers that require mutual TLS. |
| `extra_headers` | | HTTP headers to send with every request to the server. See [[Servers and login\|Servers-and-login#extra-http-headers]]. |

## Profiles

The `RBW_PROFILE` environment variable switches between separate
configurations. Each profile has its own configuration file, local vault and
agent, so you can use several accounts at once:

```sh
RBW_PROFILE=work rbw config set email you@work.example
RBW_PROFILE=work rbw get vpn
rbw get github   # the default profile
```

A profile named `work` keeps its files in `rbw-work` directories, next to the
default profile's `rbw` directories.

## Environment variables

| Variable | Effect |
| --- | --- |
| `RBW_PROFILE` | Selects a profile, see above. |
| `VISUAL`, `EDITOR` | The editor `rbw add` and `rbw edit` open. |
| `RBW_TTY` | The terminal a terminal pinentry should use, when `rbw` can't find it from stdin. |
| `RBW_AGENT` | Path of the `rbw-agent` binary to start, when it isn't on your `PATH`. |
