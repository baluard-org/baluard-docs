+++
title = "Installation"
description = "Install Baluard from the signed package repositories or direct downloads."
weight = 1
template = "page.html"
aliases = ["introduction/installation", "introduction/install/installation"]

[extra]
+++

Baluard is in active beta across desktop (Linux, Windows, and macOS), Android (Google Play and F-Droid), iOS (App Store), and browser extensions (Chrome and Firefox). See the [GitHub releases page](https://github.com/baluard-org/baluard/releases/latest) for the latest release.

## First launch

When you open Baluard for the first time, choose one of two paths:

- **Create a new vault:** Pick a master password, save your [24-word recovery phrase](@/vault/recovery-phrase.md) offline, and optionally connect online sync (GitHub, GitLab, Bitbucket, or Codeberg) so your vault stays backed up.
- **Open an online vault:** Sign in to your provider, pick your vault, and approve the new computer from an already-enrolled device (or use your 24-word phrase if no other device is nearby). See [Device management](@/vault/device-management.md).

Under **More options** on the welcome screen, you can open a vault folder already on disk. On the sign-in screen you can also recover a vault with your 24-word phrase, join a shared vault, or open a Legacy Contact kit letter.

## Debian and Ubuntu (APT)

The apt repository uses the deb822 format (default on Ubuntu 24.04+ and Debian 13+). The armored key is used directly, no dearmor step:

```bash
sudo curl -fsSL -o /usr/share/keyrings/baluard-archive-keyring.asc https://packages.baluard.app/baluard-release.asc
curl -fsSL https://packages.baluard.app/baluard.sources | sudo tee /etc/apt/sources.list.d/baluard.sources
sudo apt update && sudo apt install baluard
```

## Fedora (DNF)

Fedora 41+ with dnf 5:

```bash
sudo dnf config-manager addrepo --from-repofile=https://packages.baluard.app/baluard.repo
sudo dnf install baluard
```

On RHEL and clones (dnf 4), add the repository with:

```bash
sudo dnf config-manager --add-repo=https://packages.baluard.app/baluard.repo
```

## Arch Linux (pacman)

```bash
curl -s https://packages.baluard.app/baluard-release.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key 223310EABF1AB6FEE6BDDF3E2A531D54E6D74804
sudo tee /etc/pacman.d/baluard.conf <<'EOF'
[baluard]
SigLevel = Required DatabaseOptional
Server = https://packages.baluard.app/arch/x86_64
EOF
grep -q baluard.conf /etc/pacman.conf || echo "Include = /etc/pacman.d/baluard.conf" | sudo tee -a /etc/pacman.conf
sudo pacman -Syu baluard
```

Pacman verifies the database and package signatures against the imported release key before installing.

## Direct download

Signed release artifacts are on the [GitHub releases page](https://github.com/baluard-org/baluard/releases/latest): the AppImage for Linux, `Baluard-amd64-setup.exe` for Windows (plus `Baluard-amd64-portable.zip` if you prefer a no-installer copy), and `Baluard-arm64.dmg` for macOS (Apple Silicon; signed and notarized by Apple, so it opens without a Gatekeeper warning; open the DMG and drag Baluard to Applications).

On Windows, Defender SmartScreen shows a "Windows protected your PC" warning because the installer is unsigned. See [The Windows SmartScreen warning](@/install/windows-smartscreen.md).

On macOS the download is notarized, so the first launch needs no extra steps. To verify the dmg before opening it, compare `shasum -a 256 Baluard-arm64.dmg` with its line in `SHA256SUMS` from the same release page.

On Linux, the AppImage needs no installer, but it does need FUSE to start, and it does not add itself to your app menu. See [The Linux AppImage](@/install/linux-appimage.md).

## Command-line only (mise)

The CLI can be installed with [mise](https://mise.jdx.dev/) without sudo or a package repository. This installs the `baluard` and `baluard-daemon` commands from the signed GitHub release archives.

```bash
mise use -g github:baluard-org/baluard    # install
mise upgrade github:baluard-org/baluard   # update
mise uninstall github:baluard-org/baluard # remove
```

Notes:

- Pinning a version with `@x.y.z` does not resolve. mise prepends `v` to release tags and Baluard tags carry no prefix. Use `mise upgrade` to move between releases.
- Newly published releases stay hidden behind mise's supply-chain freshness window for a while before `mise upgrade` offers them.

## Command-line only (manual zip archive)

Download the archive and the signed checksums from the [latest release](https://github.com/baluard-org/baluard/releases/latest). The CLI archives are `Baluard-cli-amd64.zip` (Linux x86_64), `Baluard-cli-darwin-arm64.zip` (macOS Apple Silicon), and `Baluard-cli-windows-x86_64.zip` (Windows x86_64). Each carries both `baluard` and `baluard-daemon`.

```bash
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/Baluard-cli-amd64.zip
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/updater.pub
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/SHA256SUMS
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/SHA256SUMS.sig
base64 -d SHA256SUMS.sig > SHA256SUMS.minisig
minisign -V -p updater.pub -x SHA256SUMS.minisig -m SHA256SUMS
sha256sum -c SHA256SUMS
```

`sha256sum -c` reports failing lines for the artifacts you did not download; the CLI archive line must pass. Use the archive name for your platform (`Baluard-cli-amd64.zip`, `Baluard-cli-darwin-arm64.zip`, or `Baluard-cli-windows-x86_64.zip`). Extract it (`unzip Baluard-cli-amd64.zip`): `baluard` and `baluard-daemon` land side by side. Put them on your `PATH`.

## Keeping the CLI current

`baluard self-update` downloads the latest release, verifies the signed `SHA256SUMS`, and replaces the `baluard` and `baluard-daemon` binaries in place. It never downgrades, and it refuses mise-managed installs (use `mise upgrade` there).

The CLI also checks for a new release at most once every 24 hours and prints a notice on stderr until the CLI is current. Scripts, CI, and agents are exempt. Set `BALUARD_NO_UPDATE_CHECK=1` to opt out.

## Verify the repository signing key

The package repositories are signed. Before trusting repository imports, verify the signing key fingerprint:

```
223310EA BF1A B6FE E6BD DF3E 2A53 1D54 E6D7 4804
```
