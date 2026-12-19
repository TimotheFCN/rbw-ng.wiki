Releases are built and published by the
[release workflow](https://github.com/TimotheFCN/rbw-ng/blob/main/.github/workflows/release.yaml).
Tags are bare version numbers such as `1.21.0`, without a `v`.

## Cutting a release

1. On an up-to-date `main` with a clean working tree, run:

   ```sh
   tools/release X.Y.Z
   ```

   It sets the version in `Cargo.toml` and `Cargo.lock`, and moves the
   `[Unreleased]` entries of `CHANGELOG.md` under a
   `## [X.Y.Z] - YYYY-MM-DD` heading. It changes files only, and prints the
   commands that follow.
2. Read `git diff`, commit as "Release X.Y.Z" on a `release-X.Y.Z` branch,
   open a pull request and merge it once CI passes. `main` takes changes
   only through pull requests.
3. Tag the merge commit and push the tag:

   ```sh
   git switch main && git pull --ff-only
   git tag X.Y.Z
   git push origin X.Y.Z
   ```

The tag starts the workflow. It fails early if the tag doesn't match the
version in `Cargo.toml`, or `CHANGELOG.md` has no section for it. Then it:

* runs the whole test suite on the tagged commit, macOS included, unless it
  already passed in full on that commit;
* builds `rbw` and `rbw-agent` for x86_64 and aarch64 Linux (musl, static),
  packs each into `rbw-ng-X.Y.Z-<target>.tar.gz` with completions, and
  builds `.deb` packages for amd64 and arm64. It checks the archives,
  installs the packages on Debian and Ubuntu, and runs
  `tools/scripting-check` against the x86_64 build;
* builds both macOS archives on one Apple Silicon runner, with the `fido2`
  feature, for macOS 12 or later;
* attaches the archives, packages and their `.sha256` files to a draft
  GitHub release, with the changelog section as its notes.

The `publish` job then waits for approval in the `release` environment.
Review the draft first, and edit its notes on GitHub if you want a summary
above the changelog. Once approved, the job checks that every enabled
channel can publish before it publishes anything, then:

* publishes the GitHub release;
* publishes the crate to crates.io;
* pushes the updated formula to
  [TimotheFCN/homebrew-tap](https://github.com/TimotheFCN/homebrew-tap);
* pushes the updated `PKGBUILD` to the `rbw-ng-bin` AUR package. The package
  doesn't exist yet: AUR registration was closed when this was set up, so
  the `ENABLE_AUR` variable is `false` and this step is skipped.

To run a release again, for example after fixing a secret:

```sh
gh workflow run release.yaml --ref X.Y.Z
```

Steps that already happened are skipped: a published release keeps its
assets, a version already on crates.io isn't sent again, and the tap gets a
commit only when the formula changed.

## Channels and secrets

Each channel is on unless its repository variable is `false`:

| Variable | Channel | Needs |
| --- | --- | --- |
| `ENABLE_CRATES_IO` | crates.io | Trusted publishing set up on crates.io for this workflow, or else the `CARGO_REGISTRY_TOKEN` secret: a [crates.io API token](https://crates.io/settings/tokens) with the `publish-update` scope, limited to `rbw-ng`. |
| `ENABLE_HOMEBREW` | the Homebrew tap | The `HOMEBREW_TAP_TOKEN` secret: a fine-grained GitHub token with read and write access to the contents of `TimotheFCN/homebrew-tap` only. |
| `ENABLE_AUR` | `rbw-ng-bin` on the AUR | The `AUR_SSH_PRIVATE_KEY` secret: the private half of an SSH key registered on the AUR account that maintains `rbw-ng-bin`. |

An enabled channel whose secret is missing fails the `publish` job before
anything is published. The job also uploads the formula and `PKGBUILD` as
artifacts.

The `packaging/` directory holds the scripts the workflow runs: `archive.sh`
packs a build, `release-notes.sh` extracts a changelog section,
`homebrew/formula.sh` writes the formula and `aur/pkgbuild.sh` writes the
`PKGBUILD`. They run locally too, for checking a change before tagging.
