`rbw-ng` is a maintained continuation of [`rbw`](https://github.com/doy/rbw),
the unofficial command line client for Bitwarden and Vaultwarden. The commands
are still `rbw` and `rbw-agent`, and it reads the same configuration and local
database as `rbw`, so switching needs no setup.

`rbw` keeps your vault unlocked in a background agent, the way `ssh-agent`
holds SSH keys. The first command that needs the vault asks for your master
password through pinentry, or can wait for an approval from another
Bitwarden device instead. Later ones reuse the agent until it locks after `lock_timeout`
seconds of inactivity.

## Pages

* [[Installation]]: packages, prebuilt archives, building from source,
  security key support, upgrading, and switching from `rbw`.
* [[Usage]]: unlocking, also from another device, reading entries,
  searching, attachments, organizations and collections, TOTP codes,
  generating passwords.
* [[Adding and editing entries|Adding-and-editing-entries]], also in an
  organization's collections.
* [[Configuration]]: every option, the config file and profiles.
* [[Servers and login|Servers-and-login]]: bitwarden.com, self-hosted
  servers, SSO, two-factor authentication with security keys, Bitwarden's
  newer account encryption, proxies, client certificates and extra HTTP
  headers.
* [[SSH agent|SSH-agent]]: serving SSH keys from the vault, approving
  signatures, and unlocking for SSH from another device.
* [[Touch ID|Touch-ID]]: unlocking with Touch ID on macOS.
* [[Integrations]]: the helper scripts in the repository, driving `rbw`
  from other programs, and related projects.
* [[Releasing]]: how a release is cut, for maintainers.

Bugs and feature requests go to the [issue
tracker](https://github.com/TimotheFCN/rbw-ng/issues). The
[changelog](https://github.com/TimotheFCN/rbw-ng/blob/main/CHANGELOG.md) lists
what changed in each version.
