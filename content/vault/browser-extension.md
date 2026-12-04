+++
title = "Browser extension"
description = "Autofill logins and copy verification codes in Chrome or Firefox, either paired with your local Baluard app or directly from your Git vault."
weight = 11
template = "page.html"

[extra]
+++

The Baluard browser extension works in **Chrome** (and Chromium-based browsers) or **Firefox** in two modes:

- **With the Baluard desktop app (recommended):** Connects to your local app for full autofill, verification codes, passkeys, Merged Spaces, and saving or updating logins.
- **Without the desktop app (standalone view-fill mode):** Connects directly to your encrypted vault on **GitHub**, **GitLab**, or **Codeberg** so you can look up logins, autofill forms, and copy verification codes on a borrowed or locked-down computer.

## What it does

- **Autofill logins:** Shows entries matching the current website in the toolbar popup and via an optional Baluard button inside login fields. Entries only fill when you click them, never automatically on page load.
- **Verification codes (TOTP):** Copy 2FA codes from the popup, fill a code field inline, or copy the verification code automatically right after filling a login.
- **Clipboard auto-clear:** Passwords, usernames, and verification codes copied from the extension are wiped from your clipboard after a set delay (1 minute by default).
- **Passkeys (desktop app mode):** Optionally answer website passkey sign-in and registration prompts with passkeys stored in your vault. See [Passkeys in your browser](@/vault/passkeys.md) for details.
- **Merged Spaces (desktop app mode):** Entries from your personal vault and any unlocked Spaces appear together. If a Space is locked, you can request an unlock directly from the popup.

Standalone view-fill mode is strictly read-only: it cannot add, edit, or delete entries, register or sign with passkeys, or open Team Shared Spaces where you are a non-Owner member.

## How it works

### Desktop app mode (default)

In desktop mode, the extension is a thin bridge client that holds **no master password and no vault keys**.

- **Local bridge:** Your browser talks to the local Baluard daemon through a native messaging host (`baluard-nmh`) installed alongside the desktop app.
- **Strict origin matching:** The extension compares the page's exact origin (scheme, host, and port) against your saved entry URLs. A login saved for `https://example.com` will not fill on `http://example.com` or on a different port.
- **Private tab checks:** To show the matching-entry count on the toolbar badge, the extension checks the active tab URL against the local daemon over local IPC. Nothing is sent to any remote server.
- **Desktop app required:** Because all decryption happens in the desktop app, this mode only works while the Baluard desktop app is running and unlocked.

### Standalone Git mode (view-fill only)

In standalone mode, the extension fetches your encrypted vault files directly from your Git provider over HTTPS and decrypts them locally inside the browser using Baluard's WebAssembly crypto core. No Baluard server is involved, and the browser is never enrolled as a vault device.

- **Ephemeral by default:** Unlocking requires your 24-word recovery phrase (and optionally your master password). When **Remember this vault on this browser** is unchecked, nothing is saved to disk and locking or closing the browser clears the unlocked vault from memory.
- **Optional remembered vaults:** On a personal browser, you can check **Remember this vault on this browser** (requires your master password). The extension encrypts your recovery phrase and provider token in local browser storage with AES-256-GCM under a key derived from your master password and a per-vault random salt (Argon2id), so future unlocks only ask for your master password.
- **Multiple vaults on one browser:** You can remember multiple vaults (for example, different users on a shared browser), switch between them at the unlock screen, or remove any saved vault with **Forget this vault**.

## How to set it up

### Option A: Connect to the Baluard desktop app

1. **Install the Baluard desktop app.** The desktop installer (and the Linux AppImage on first launch) automatically registers the native messaging host for Chrome, Chromium browsers, and Firefox.
2. **Install the browser extension** in Chrome or Firefox from [baluard.app](https://baluard.app).
3. **Start pairing in the desktop app:** Open Baluard, unlock your vault, go to **Settings -> Browser connect**, and click **Add browser extension**. The app shows an 8-character **Pairing code**.
4. **Connect from the browser:** Click the Baluard icon in your browser toolbar, click **I have Baluard installed**, enter the 8-character pairing code, and click **Connect to Baluard**.
5. **Approve the request:** Return to the Baluard desktop app and click **Approve**.

You can view connected browsers or disconnect one anytime by clicking **Revoke** in **Settings -> Browser connect**.

### Option B: Use without the desktop app (standalone Git mode)

1. **Install the browser extension** in Chrome or Firefox from [baluard.app](https://baluard.app).
2. **Choose standalone mode:** Click the Baluard icon in your browser toolbar and click **Use without the app (view-fill only)**.
3. **Step 1: Choose your host.** Pick **GitHub**, **GitLab**, or **Codeberg** (or expand **Advanced (custom server)** to enter a self-hosted API URL), then click **Continue**.
4. **Step 2: Sign in.** For **GitHub** or **GitLab**, click **Sign in with GitHub** / **Sign in with GitLab** and enter the shown code in the opened browser tab, or paste a read-only Personal Access Token. For **Codeberg**, paste a read-only access token.
5. **Step 3: Pick your vault.** Select your vault repository from the list (vault repositories show a **Vault** badge), or use **Enter repository manually (Advanced)** to type `account/repo` and the branch name.
6. **Step 4: Unlock.** Enter your 24-word recovery phrase (and optionally your master password). Leave **Remember this vault on this browser** unchecked on shared or borrowed computers, then click **Unlock vault**.

You can switch between desktop mode and standalone mode at any time from the popup buttons or the **Switch to Baluard app** button.

## How to use it

- **Fill from the toolbar:** Click the Baluard icon in your browser toolbar to see logins matching the current site. Click **Fill**, or use the copy buttons for the username, password, or verification code.
- **Fill inline:** Click the small Baluard button inside a username, password, or verification code field and pick the entry you want to fill.
- **Manage standalone sessions:** In standalone mode, use **Sync** to pull the latest encrypted changes from your Git host, **Lock** to clear the unlocked vault from memory, **Add another vault** to connect another account, or **Forget this vault** to wipe a remembered vault from browser storage.
- **Adjust extension settings:** Open the gear icon in the extension popup to configure:
  - **Show fill suggestions on login forms:** Toggle the inline Baluard button on form fields.
  - **Copy verification codes when filling:** Automatically copy the TOTP code when you fill a login.
  - **Clear clipboard after:** Choose `10 seconds`, `30 seconds`, `1 minute`, `2 minutes`, or `Never`.
  - **Offer passkeys:** Toggle browser passkey interception (desktop app mode).
  - **Make Baluard the default password manager:** Turn off the browser's built-in prompt to save passwords so only Baluard handles them.

If desktop mode says **Vault locked** or **Open the Baluard app**, open and unlock the desktop app to resume filling.
