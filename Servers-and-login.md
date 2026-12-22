## bitwarden.com

The official server tends to flag command line traffic as bot traffic (see
[bitwarden/cli#383](https://github.com/bitwarden/cli/issues/383)). Register
each device that runs `rbw` before logging in:

```sh
rbw register
```

It asks for your [personal API
key](https://bitwarden.com/help/personal-api-key/), the `client_id` and
`client_secret` from the web vault's security settings. Registration only has
to happen once per device and profile.

For an account on Bitwarden's EU servers, set `base_url` to their API
server. `rbw` finds the identity, notifications and web vault addresses from
it:

```sh
rbw config set base_url https://api.bitwarden.eu
```

## Self-hosted servers and Vaultwarden

Point `base_url` at the server:

```sh
rbw config set base_url https://vault.example.com
```

The identity and notifications URLs default to `/identity` and
`/notifications` under `base_url`. Set `identity_url` or `notifications_url`
only when your server puts them somewhere else.

## SSO

For an organization that logs in with SSO, set its identifier:

```sh
rbw config set sso_id my-org
```

`rbw login` then opens the organization's SSO page in your browser and waits
for it to redirect back to a local port. With a self-hosted server whose web
vault isn't at `base_url`, set `ui_url` to the web vault's address too.

`rbw login` also prints the address of the SSO page. Open it by hand when no
browser opens, or when one opens on another computer, as under WSL. The
browser has to reach `http://localhost:PORT` on the computer `rbw` runs on,
a port from 8065 to 8069: over SSH, forward it with `ssh -L`. The login gives
up after 10 minutes, or when you press Ctrl-C.

## Two-factor authentication

`rbw` supports these second factors:

* Authenticator app (TOTP)
* Email
* [Yubico OTP](https://support.yubico.com/hc/en-us/articles/360013712639-Testing-Yubico-OTP)
* Security keys over USB (FIDO2, or U2F for older keys), in builds with the
  `fido2` feature, see [below](#security-keys)

Duo isn't supported, and neither are WebAuthn authenticators other than a USB
security key, such as a passkey on a phone. If your account uses only those,
add one of the supported factors to it. `rbw` then uses that one, and you can
keep using your preferred one in other clients.

When the account has several, `rbw` asks for the first it has of an
authenticator app code, a YubiKey OTP, a security key and an emailed code.

For an emailed code, `rbw` has the server send it, then asks for it through
pinentry. The prompt stays open for at least ten minutes, so that the mail
has time to arrive.

The first login from a new device can also ask for a verification code that
Bitwarden sends by email. `rbw` asks for it through pinentry.

### Security keys

Security keys need an `rbw` built with the `fido2` feature: the macOS
archives and Homebrew on macOS have it, and on Linux you build it yourself
(see [[Installation|Installation#security-keys]]). Without it, an account
whose only second factor is a security key can't log in with `rbw`.

When a login gets to the security key, `rbw` prints "Touch your security
key." Touch it, and if the key asks for its PIN, `rbw` asks for it through
pinentry. If no key is touched in time, or you decline on the key, and the
account has email as a second factor too, the login goes on with an emailed
code instead.

A program that logs in without a terminal asks for the security key with
`rbw login --method 7`, with the key's PIN, if any, in `RBW_CODE`. See
[Security keys](https://github.com/TimotheFCN/rbw-ng/blob/main/docs/scripting.md#security-keys)
in docs/scripting.md for the steps and the error codes.

The key signs only for the web vault's own address, `ui_url`, whatever the
server asks, the way a browser only lets a page use a key for its own site.
If your web vault isn't at `base_url`, set `ui_url` to the address you open
it at.

On Linux, `rbw-agent` opens the key through `/dev/hidraw*`. systemd 244 and
later let the person logged in at the computer open security keys. On other
systems, install the udev rules of libfido2.

## Bitwarden's newer account encryption

Accounts created on Bitwarden since November 2026, and older ones that an
official client has moved over, use Bitwarden's newer ("V2") account
encryption. They work like any other account in `rbw`, with every way of
logging in and unlocking. `rbw` doesn't show bank accounts, passports and
driver's licences, which Bitwarden added at the same time, nor other entry
types it doesn't know.

* Personal entries that `rbw` creates or edits in such an account are saved
  in the newer format, as the official clients do, and rbw-ng 1.20 and
  earlier can't read them. Update every copy of `rbw` that reads the account.
* Unlocking checks the signatures over the account's keys, and fails with a
  message that the keys may have been tampered with on the server if they
  don't hold, or if they are older than the keys the account had before on
  this computer. An account that was deleted and made again under the same
  address fails this check too: run `rbw purge`, then log in again.

## Proxies

`rbw` sends its requests, and the agent listens for the server's change
notifications, through the proxy that `HTTPS_PROXY` (for an `https` server),
`HTTP_PROXY` (for an `http` server) or `ALL_PROXY` names, except to the hosts
that `NO_PROXY` lists. List a server on your own network there if the proxy
can't reach it.

```sh
export HTTPS_PROXY=http://proxy.example.com:3128
export HTTPS_PROXY=socks5h://user:password@proxy.example.com:1080
```

* `http://` and `https://` name an HTTP proxy, as does an address without a
  scheme.
* `socks5h://` names a SOCKS5 proxy that also looks up the server's name.
  With `socks5://`, `rbw` looks it up.
* `socks4a://` and `socks4://` are the same two for a SOCKS4 proxy.
* `socks://`, which GNOME sets, means `socks4://`, as for curl. If the proxy
  only speaks SOCKS5, use `socks5h://`.

When a variable names a proxy that `rbw` can't use, requests fail with an
error that names the variable. Before 1.23.0, `rbw` ignored such a value and
connected directly, SOCKS5 proxies made every request fail, and the
notifications went around the proxy.

The agent keeps the variables it started with. After changing them, run
`rbw stop-agent`, so that the next command starts an agent with the new
ones. An agent that runs as a service (`rbw ssh-agent install`) takes them
from the service manager: set them with `systemctl --user set-environment`
(and in `~/.config/environment.d` for the next login) or `launchctl setenv`,
then run `rbw stop-agent`.

An HTTP proxy has to allow a tunnel (`CONNECT`) for the notifications. Where
they can't get through, changes made in other clients arrive at the next
sync, every `sync_interval` seconds, or with `rbw sync`.

## Client certificates

For a server that requires mutual TLS, give `rbw` a PEM file holding the
client certificate and its private key:

```sh
rbw config set client_cert_path ~/.config/rbw/client.pem
```

## Extra HTTP headers

`extra_headers` adds headers to every request `rbw` sends to the server, for a
server behind Cloudflare Access or another proxy that checks a header. They go
to the API, identity and notifications URLs, including the notifications
websocket. The SSO login page opens in your browser, which doesn't send them.

Set one header per command:

```sh
rbw config set extra_headers.CF-Access-Client-Id 0123abcd.access
rbw config set extra_headers.CF-Access-Client-Secret 0123456789abcdef
rbw config unset extra_headers.CF-Access-Client-Secret  # remove one
rbw config unset extra_headers                          # remove all
```

In the config file they are an object of names and values:

```json
"extra_headers": {
  "CF-Access-Client-Id": "0123abcd.access",
  "CF-Access-Client-Secret": "0123456789abcdef"
}
```

With extra headers or a client certificate set, `rbw` follows HTTP redirects
only within the same scheme, host and port, or from `http` to `https` on the
same host at the usual ports, because another server would receive them too.
If your server redirects elsewhere, set `base_url` to the final address.

Header names are case-insensitive, so setting a header again under another
spelling replaces it. Headers that `rbw` sets itself or that belong to the
connection can't be set: `Authorization`, `Auth-Email`, `Content-Type`,
`Content-Length`, `Device-Type`, `Host`, `User-Agent`, `Bitwarden-*`, the
connection headers (`Connection`, `Keep-Alive`, `Proxy-Connection`, `TE`,
`Trailer`, `Transfer-Encoding`, `Upgrade`) and `Sec-WebSocket-*`. A proxy that
wants HTTP basic authentication in `Authorization` can't work, since the
Bitwarden API uses that header. `Proxy-Authorization` and `Cookie` are
allowed. `rbw config set` refuses an invalid or reserved header. If one is
written into the file by hand, commands that contact the server fail with an
error naming it.

The values are stored in plain text in the config file, like the rest of the
configuration, and `rbw config show` prints them. `rbw` makes the config file
readable only by its owner once it holds extra headers. A value given to
`rbw config set` also ends up in your shell history.
