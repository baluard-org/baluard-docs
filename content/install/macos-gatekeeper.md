+++
title = "macOS first launch"
description = "Baluard is signed and notarized, so macOS opens it directly. How to verify your download and what changes with an old copy."
weight = 3
aliases = ["introduction/macos-gatekeeper", "introduction/install/macos-gatekeeper"]
template = "page.html"

[extra]
+++

## Baluard opens normally

Baluard's macOS app is signed with a Developer ID certificate and notarized by Apple. Notarization means Apple scanned a copy of the app for malware and approved it. The download also carries a stapled ticket, so the check works even offline.

Install like any App Store app: unzip the download, drag Baluard to Applications, and double-click. It starts. No warnings, no settings detour, no Terminal commands.

## Verify the download

Verification stays good practice even for a notarized app. Every release publishes a `SHA256SUMS` file, and that file is signed with Baluard's minisign key.

Verify the zip you downloaded against it:

```bash
shasum -a 256 ~/Downloads/Baluard-macos-aarch64.zip
```

Compare the output with the `Baluard-macos-aarch64.zip` line in `SHA256SUMS` from the same release page. If they match, the file you have is the file we published. The manual minisign steps for verifying the list itself are in [Installation](@/install/installation.md), and they work the same way on macOS.

Then the usual rules: download only from the official [GitHub releases](https://github.com/baluard-org/baluard/releases/latest) or [baluard.app](https://baluard.app), never from a mirror or a link someone sent you. Baluard is open source under GPL-3.0-or-later, so the code you run is the code you can read.

## Older copies and unofficial downloads

A Gatekeeper warning on Baluard means the copy is not the current official one. It appears when the download came from somewhere other than the release page, or when a copy from a release published before notarization is still installed. Install the current release over the old copy, or download fresh from [GitHub releases](https://github.com/baluard-org/baluard/releases/latest) and drag it to Applications. macOS remembers your choice per app version, so once a notarized Baluard is in place, no further steps are needed.
