+++
title = "iOS app and AutoFill"
description = "Install Baluard on iPhone or iPad, connect your vault, and enable the AutoFill extension for passwords, passkeys, and one-time codes."
weight = 6
template = "page.html"

[extra]
+++

Baluard runs natively on iPhone and iPad with local vault encryption, biometric unlock, git and folder sync, passkeys, and system-wide AutoFill. It requires iOS 17 or later. One-time codes in AutoFill require iOS 18 or later.

## Install on iOS

Install Baluard from the [App Store](https://apps.apple.com/app/baluard-password-manager/id6844615233).

## Connect your vault

On first launch, you can create a new vault or bring an existing one onto your phone:

- **Online vault (GitHub, GitLab, Bitbucket, or Codeberg):** Sign in to your provider to clone your vault, enter your master password, and tap **Ask another device to approve** to finish enrollment from an already-enrolled desktop or phone. If no other device is nearby, use the 24-word recovery phrase fallback instead.
- **More options (folder sync, peer-to-peer, or recovery):** Tap **More options** on the welcome screen to pair with a synced folder ([Folder sync](@/sync/folder-sync.md)), sync directly with your enrolled devices ([Peer-to-peer sync](@/sync/peer-to-peer-sync.md)), or recover with a 24-word recovery kit.
- **Biometric unlock:** After unlocking with your master password, Baluard offers to enable biometric quick unlock so daily unlocks use Face ID or Touch ID.

## Set up iOS AutoFill

1. Open Baluard and go to **Settings -> Autofill**.
2. Tap **Open** to jump to the iOS AutoFill settings.
3. Enable Baluard under **AutoFill Passwords and Passkeys**. The exact path depends on your iOS version.

With AutoFill enabled, Baluard offers logins, passkeys, and one-time codes in the system password bar and credential lists. When your vault is locked, tapping a Baluard suggestion asks for biometric unlock first.

### Passkeys on iOS

The Baluard AutoFill extension handles passkey sign-in and registration prompts on iOS 17 and later. See [Passkeys in your browser and apps](@/vault/passkeys.md) for passkey behavior across desktop and mobile.

## Sync settings on iOS

Open **Settings -> Sync** to control how your phone syncs with your remote repository, folder, or paired devices:

- **Sync when I unlock the vault:** Pulls and pushes when you unlock your vault.
- **Sync after every change I make:** Automatically syncs after you add, edit, or delete an entry.
- **Sync when app returns to foreground:** Refreshes the vault when you switch back to Baluard.
- **Background sync:** Runs periodic background syncs using iOS background tasks. This uses more battery, so most users can leave it off.
- **Sync over Wi-Fi only:** Skips automatic syncs on cellular data. Manual **Sync now** still works.
- **Direct peer-to-peer sync:** Enable **Direct peer-to-peer sync** to sync with your enrolled devices without a cloud account.

> [!WARNING]
> P2P-only has no off-device backup: losing all enrolled devices loses your vault unless you also pair it with a Git or folder backup.

## Good to know

- **No hardware security keys on iOS:** iOS does not support FIDO2 hardware security keys for Baluard. Use your master password, biometrics, and the 24-word recovery phrase.
- **Baluard Supporter on the App Store:** The App Store build gates automatic background sync, P2P sync, and shared vaults behind the optional Baluard Supporter subscription (9.99 USD per year with a 14-day free trial). Local vaults, TOTP codes, and manual git sync stay free. The desktop apps and CLI carry no feature gates.
