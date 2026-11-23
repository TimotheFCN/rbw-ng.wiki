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
for it to redirect back to a local port. With a self-hosted server, set
`ui_url` to its web vault address too.

## Two-factor authentication

`rbw` supports these second factors:

* Authenticator app (TOTP)
* Email
* [Yubico OTP](https://support.yubico.com/hc/en-us/articles/360013712639-Testing-Yubico-OTP)

WebAuthn, passkeys and Duo aren't supported. If your account uses only those,
add one of the supported factors to it. Bitwarden then lets you pick it in
`rbw`, and you can keep using your preferred one in other clients.

The first login from a new device can also ask for a verification code that
Bitwarden sends by email. `rbw` asks for it through pinentry.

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

With extra headers set, `rbw` follows HTTP redirects only within the same
host, because a redirect to another host would receive the headers too.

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
