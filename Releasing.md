Releases are built and published by the
[release workflow](https://github.com/TimotheFCN/rbw-ng/blob/main/.github/workflows/release.yaml).
Tags are bare version numbers such as `1.18.1`, without a `v`.

## Cutting a release

1. Move the changelog entries under a `## [X.Y.Z] - YYYY-MM-DD` heading in
   `CHANGELOG.md`.
2. Set `version` in `Cargo.toml` and run `cargo check` to update
   `Cargo.lock`.
3. Commit, open a pull request and merge it once CI passes.
4. Tag the merge commit and push the tag:

   ```sh
   git tag -a X.Y.Z -m "rbw-ng X.Y.Z"
   git push origin X.Y.Z
   ```

The tag starts the workflow. It fails early if the tag doesn't match the
version in `Cargo.toml`. Then it:

* builds `rbw` and `rbw-agent` for x86_64 and aarch64 Linux (musl, static) and
  macOS, packs each into `rbw-ng-X.Y.Z-<target>.tar.gz` with completions, and
  builds `.deb` packages for amd64 and arm64;
* creates the GitHub release with the changelog section as its notes, and
  attaches the archives, packages and their `.sha256` files;
* publishes the crate to crates.io;
* pushes the updated formula to
  [TimotheFCN/homebrew-tap](https://github.com/TimotheFCN/homebrew-tap);
* pushes the updated `PKGBUILD` to the `rbw-ng-bin` AUR package. The package
  doesn't exist yet: AUR registration was closed when this was set up, so the
  `AUR_SSH_PRIVATE_KEY` secret isn't set and this step is skipped. The first
  push after the secret is added creates the package.

Edit the release notes on GitHub afterwards if you want a summary above the
changelog.

To rerun a release, for example after adding a secret, start the workflow by
hand from the Actions tab with the existing tag. It replaces the release
assets, skips crates.io if the version is already there, and commits to the
tap only when the formula changed.

## Secrets

The workflow reads these repository secrets. Each is optional. A missing one
skips its step with a notice, and the workflow still uploads the formula and
`PKGBUILD` it would have pushed as artifacts.

| Secret | What it is |
| --- | --- |
| `CARGO_REGISTRY_TOKEN` | A [crates.io API token](https://crates.io/settings/tokens) with the `publish-update` scope, limited to `rbw-ng`. The very first publish needs the `publish-new` scope. |
| `HOMEBREW_TAP_TOKEN` | A fine-grained GitHub token with read and write access to the contents of `TimotheFCN/homebrew-tap` only. |
| `AUR_SSH_PRIVATE_KEY` | The private half of an SSH key registered on the AUR account that maintains `rbw-ng-bin`. |

The `packaging/` directory holds the scripts the workflow runs: `archive.sh`
packs a build, `release-notes.sh` extracts a changelog section,
`homebrew/formula.sh` writes the formula and `aur/pkgbuild.sh` writes the
`PKGBUILD`. They run locally too, for checking a change before tagging.
