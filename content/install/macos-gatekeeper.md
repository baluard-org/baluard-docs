+++
title = "The macOS Gatekeeper warning"
description = "Baluard is signed and notarized, so Gatekeeper opens it directly. What to do if you still see a warning."
weight = 3
aliases = ["introduction/macos-gatekeeper", "introduction/install/macos-gatekeeper"]
template = "page.html"

[extra]
+++

## What changed

Baluard's macOS app is signed with a Developer ID certificate and notarized by Apple. Notarization means Apple scanned a copy of the app for malware and approved it. The download also carries a stapled ticket, so the check works even offline.

This means Gatekeeper opens Baluard like any app from the App Store: double-click the app in Applications and it starts. No warning, no settings detour, no Terminal commands.

## If you still see a warning

A Gatekeeper warning on a fresh Baluard download means the file did not come from the official release page. Download `Baluard-macos-aarch64.zip` from the [GitHub releases](https://github.com/baluard-org/baluard/releases/latest) or [baluard.app](https://baluard.app), unzip it, and drag Baluard to Applications.

The warning can also appear if you still have an app from a release published before notarization. Install the current release over it, or remove the old copy and download again. macOS remembers your choice per app version, so once a notarized Baluard is in place, no further steps are needed.

## Check the download first

Verification stays good practice even for a notarized app. Every release publishes a `SHA256SUMS` file, and that file is signed with Baluard's minisign key.

Verify the zip you downloaded against it:

```bash
shasum -a 256 ~/Downloads/Baluard-macos-aarch64.zip
```

Compare the output with the `Baluard-macos-aarch64.zip` line in `SHA256SUMS` from the same release page. If they match, the file you have is the file we published. The manual minisign steps for verifying the list itself are in [Installation](@/install/installation.md), and they work the same way on macOS.

Then the usual rules: download only from the official [GitHub releases](https://github.com/baluard-org/baluard/releases/latest) or [baluard.app](https://baluard.app), never from a mirror or a link someone sent you. Baluard is open source under GPL-3.0-or-later, so the code you run is the code you can read.
