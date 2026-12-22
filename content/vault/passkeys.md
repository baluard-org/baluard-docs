+++
title = "Passkeys in your browser and apps"
description = "Sign in to sites with the passkeys stored in your vault, through the browser extension or the mobile AutoFill provider."
weight = 8
template = "page.html"

aliases = ["introduction/vault/passkeys"]

[extra]
+++

A passkey is a sign-in credential that lives on your devices instead of a password. Baluard stores passkeys inside your login entries, encrypted and synced like everything else in your vault. The browser extension and the mobile AutoFill provider let you use them on websites: when a site asks for a passkey, Baluard answers with one from your vault.

Passkeys are optional. Baluard works fine without them, and sites that still use passwords keep working as always.

## In the browser extension

1. [Install the browser extension](https://baluard.app) and pair it with the desktop app or with the app on your phone. The signing happens in the app, and the browser never sees your passkey's private key.
2. Open the extension popup and go to settings.
3. Turn on **Offer passkeys**.

While the setting is on, the toolbar icon shows a PK mark on sites where Baluard can answer passkey requests.

The setting starts off because the extension answers passkey requests on every site you visit while it is on. The switch is global, not per site: turn it on only if you use passkeys with Baluard.

If the settings page says "This browser cannot offer passkeys", your browser lacks the API Baluard needs. Update the browser, or manage your passkeys from the entry view in the desktop app.

## On your phone

The Android and iOS apps can answer passkey prompts directly through the system credential provider. Android also pairs with the browser extension for passkey requests on a computer.

- **Android:** Open **Settings -> Autofill**, tap **Passkeys (sign in with saved passkeys)**, then **Open** to select Baluard as your passkey provider in Android settings. Vaults guarded by a hardware security key do not support mobile autofill.
- **iOS:** Open **Settings -> Autofill**, tap **Open**, and enable Baluard under **AutoFill Passwords and Passkeys**. The AutoFill extension handles passkey sign-in and registration on iOS 17 and later.

## How a sign-in feels

When a site asks for a passkey, a small Baluard window opens:

- **Sign in:** if your vault has a passkey for the site, Baluard asks which one to use, then signs you in.
- **Save a new one:** if you register a new passkey, Baluard offers to store it in an existing entry or a new one.
- **Already stored:** if the site already has a passkey in your vault, Baluard tells you and offers to use it instead.
- **Nothing stored:** if you have no passkey for the site, Baluard tells you, and the site's usual sign-in methods stay available.

If your vault is locked, Baluard asks you to unlock the app first, then try again. On many sites the passkey also appears as a suggestion in the username field, so you can pick it without leaving the form.

When Baluard cannot answer a request, it steps aside and your browser's own passkey flow takes over. A site that demands a hardware security key keeps working.

## Limits worth knowing

- **Browser extension:** Passkeys work in the browser where the extension runs, paired with the desktop app or with the app on your phone. Phone pairing asks for consent on the phone for each passkey request. Borrowed-computer mode is read-only and cannot sign with passkeys.
- **Bitwarden import:** Bitwarden JSON exports include a passkey's private key when the credential has one, and Baluard imports it so the passkey can sign. A metadata-only passkey stays view-only and cannot sign; register it again with the site.
- **Signing needs the app:** If the vault is locked, passkey sign-ins wait for an unlock. If the desktop app is not running and no phone is paired, Baluard steps aside and your browser's own passkey flow answers instead.
