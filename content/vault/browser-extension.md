+++
title = "Browser extension"
description = "Autofill logins and copy verification codes in Chrome or Firefox, with the Baluard app on your computer or phone, or on a borrowed computer."
weight = 11
template = "page.html"

[extra]
+++

The Baluard browser extension works in **Chrome** (and Chromium-based browsers) or **Firefox** in three ways:

- **Use with the Baluard app on your computer (Recommended):** Best for your own computer. Connects to your local Baluard app for full autofill, verification codes, passkeys, Shared Spaces, and saving or updating logins.
- **Use with the Baluard app on your phone:** Pair the extension with Baluard on an Android phone when you want full autofill and passkeys without the desktop app. Each request asks for approval on the phone.
- **Use on a borrowed computer:** Connects directly to your online vault on **GitHub**, **GitLab**, **Bitbucket**, or **Codeberg** so you can look up and fill logins without installing any Baluard app.

## What it does

- **Autofill logins:** Shows entries matching the current website in the toolbar popup and via an optional Baluard button inside login fields. Entries only fill when you click them, never automatically on page load.
- **Verification codes (2FA):** Copy 2FA codes from the popup, fill a code field inline, or copy the verification code automatically right after filling a login.
- **Clipboard auto-clear:** Passwords, usernames, and verification codes copied from the extension are wiped from your clipboard after a set delay (1 minute by default).
- **Passkeys (with the Baluard app on your computer or phone):** Answer website passkey sign-in and registration prompts with passkeys stored in your vault. See [Passkeys in your browser and apps](@/vault/passkeys.md).
- **Shared Spaces (with the Baluard app):** Entries from your personal vault and any unlocked Spaces appear together. If a Space is locked, you can request an unlock directly from the popup.

Borrowed-computer (standalone) mode is read-only: it cannot add, edit, or delete entries, register or sign with passkeys, or open Team Shared Spaces where you are not the Owner.

## How to set it up

### Option A: Use with the Baluard app (Recommended)

1. **Install the Baluard desktop app.** The desktop installer (and the Linux AppImage on first launch) automatically registers the browser bridge for Chrome, Chromium browsers, and Firefox.
2. **Install the browser extension** in Chrome or Firefox from [baluard.app](https://baluard.app).
3. **Start pairing in the desktop app:** Open Baluard, unlock your vault, go to **Settings -> Browser connect**, and click **Add browser extension**. The app shows an 8-character **Pairing code**.
4. **Connect from the browser:** Click the Baluard icon in your browser toolbar, choose **Use with the Baluard app**, enter the 8-character pairing code, and click **Connect to Baluard**.
5. **Approve the request:** Return to the Baluard desktop app and click **Approve**.

You can view connected browsers or disconnect one anytime by clicking **Revoke** in **Settings -> Browser connect**.

### Option B: Pair with the Baluard app on your phone

Use this when you want the full extension with passkeys on a computer that does not have the desktop app.

1. **Install the browser extension** in Chrome or Firefox from [baluard.app](https://baluard.app).
2. **Start pairing in the extension:** Open the extension popup, go to **Settings -> Sync**, and click **Pair a phone** under **Phone**. A pairing tab opens with a QR code.
3. **Scan from your phone:** On your Android phone, open Baluard and go to **Settings -> Sync -> Direct peer-to-peer sync**, then tap **Scan pairing QR** under **Paired browsers**. Scan the code. iOS cannot scan the pairing QR yet; pair the extension with the desktop app or an Android phone instead.
4. **Confirm the code:** Both screens show the same 12-digit code. Confirm it on both sides.
5. **Use the extension:** Requests go to your phone for approval. Keep Baluard open and unlocked on the phone while you use the browser.

You can test the connection, remove the pairing, or set custom relay URLs under **Settings -> Sync -> Phone** in the extension.

### Option C: Use on a borrowed computer (no Baluard app needed)

On a borrowed or locked-down computer, you can open your vault directly in the browser without carrying your 24-word recovery phrase. When using **GitHub**, your desktop or mobile app can approve a temporary browser session remotely.

1. **Install the browser extension** in Chrome or Firefox from [baluard.app](https://baluard.app).
2. **Choose borrowed-computer mode:** Click the Baluard icon in your toolbar and select **Use on a borrowed computer**.
3. **Choose your host:** Pick **GitHub**, **GitLab**, **Bitbucket**, or **Codeberg** (expand **Advanced (custom server)** only if you self-host), then click **Continue**.
4. **Sign in:** For **GitHub** or **GitLab**, click **Sign in with GitHub** / **Sign in with GitLab** and enter the short code shown on screen in the opened tab. Power users can also expand the advanced token option to paste a read-only Personal Access Token (required for **Codeberg**). For **Bitbucket**, paste an Atlassian API token formatted as `email:token`.
5. **Pick your vault:** Select your vault repository from the list (vault repositories show a **Vault** badge), or expand **Enter repository manually** to type `account/repo` and the branch name.
6. **Unlock your vault:**
   - **Approve from Desktop / Mobile instead (GitHub, recommended):** Enter your **Master password** and click **Request approval**. The browser shows an **8-character code**. Open your Baluard desktop or mobile app, enter that code and your master password in the approval prompt, and click **Approve**. Your browser unlocks automatically for this session without touching your 24-word recovery phrase.
   - **Use your 24-word recovery phrase (fallback, or GitLab / Bitbucket / Codeberg):** Expand the recovery phrase fallback, enter your 24 words (and optionally your master password), and click **Unlock vault**. Leave **Remember this vault on this browser** unchecked on shared or borrowed computers.

You can switch between **Use with the Baluard app** and **Use on a borrowed computer** anytime from the popup or by opening **Settings -> Show welcome guide** in the extension. Phone pairing is managed under **Settings -> Sync -> Phone**.

## How to use it

- **Fill from the toolbar:** Click the Baluard icon in your browser toolbar to see logins matching the current site. Click **Fill**, or use the copy buttons for the username, password, or verification code.
- **Fill inline:** Click the small Baluard button inside a username, password, or verification code field and pick the entry you want to fill.
- **Manage standalone sessions:** In borrowed-computer mode, use **Sync** to pull the latest changes from your host, **Lock** to clear the unlocked vault from memory, **Add another vault** to connect another account, or **Forget this vault** to wipe a remembered vault from browser storage.
- **Adjust extension settings:** Open the gear icon in the extension popup to configure:
  - **Autofill & Verification codes:** Toggle **Show fill suggestions on login forms** and **Copy verification codes when filling**.
  - **Clipboard & Passkeys:** Set **Clear clipboard after** (`10 seconds`, `30 seconds`, `1 minute`, `2 minutes`, or `Never`), toggle **Offer passkeys**, and set **Make Baluard the default password manager** to silence the browser's built-in password prompt.
  - **Advanced:** Expand **Advanced** for passkey diagnostics and **Show welcome guide** if you want to revisit the initial setup choices.

If desktop mode says **Vault locked** or **Open the Baluard app**, open and unlock the desktop app to resume filling.

## Technical details (power users)

- **Desktop app mode:** The extension is a thin bridge client that holds no master password and no vault keys. It communicates with the local Baluard daemon over native messaging (`baluard-nmh`). Origin matching is strict (scheme, host, and port must match), and badge count checks happen locally over IPC.
- **Phone pairing:** The extension pairs with the phone over the tether relay using Noise XN for pairing and Noise NK for sessions. The QR carries the pairing code, both screens confirm a 12-digit short authentication string, and every request asks for consent on the phone. The extension stores the pairing identity seed, pairing pins, and relay settings in local browser storage.
- **Remote browser approval (GitHub):** When you choose **Approve from Desktop / Mobile instead**, the browser generates an ephemeral in-memory hybrid post-quantum keypair (X-Wing) and posts a one-time access request via GitHub's side-channel notes ref (`refs/notes/baluard-msgs`). Your desktop or mobile app verifies both your master password (KEK) and the 8-character Crockford code (Argon2id + HMAC-SHA256) before wrapping a temporary read-only session grant to the browser's ephemeral key. No reusable device key is ever committed to Git, and closing or locking the browser clears the session from memory.
- **Optional remembered vaults:** On a personal browser where you check **Remember this vault on this browser** (24-word phrase flow), the extension encrypts the phrase and provider token in local browser storage with AES-256-GCM under an Argon2id key derived from your master password and a per-vault random salt.
