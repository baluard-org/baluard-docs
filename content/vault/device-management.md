+++
title = "Device management"
description = "Add a new computer or phone by approving it from an existing device, see which devices have synced, and revoke lost or stolen ones."
weight = 13
template = "page.html"

[extra]
+++

Every computer or phone that syncs with your Baluard vault is enrolled as a device with its own device key. You can add a new device in seconds from an already-enrolled device without typing your 24-word recovery phrase, review active devices, and revoke any device you no longer use or trust.

## View your devices

- **Desktop:** Open **Settings -> Devices**.
- **Mobile:** Open **Settings -> Security -> Manage devices**.

Each entry shows:

- **This device:** Marks the computer or phone you are currently using.
- **Last sync:** Shows when each device last synced with the vault.
- **Status:** Reflects recent activity (**Active**, **Idle**, **Stale**, or **Dormant**).

## Add a new device (recommended, no 24-word phrase needed)

When you set up Baluard on a second computer or phone and you already have an enrolled device nearby:

1. Install Baluard on the new device, choose **Open an existing vault** (or **Open an online vault**), and sign in to your [git provider](@/sync/git-providers.md).
2. Enter your **Master password** and choose **Approve from another device (no 24 words)** on desktop or **Ask another device to approve** on mobile. The new device displays an **8-character code**.
3. Open Baluard on an already-enrolled desktop or mobile device and unlock your vault.
4. Enter the 8-character code and your master password in the pending device approval prompt, then click **Approve**.
5. The new device completes enrollment and unlocks automatically.

### Fallback when no other device is available

If you do not have an already-enrolled device with you (or if you sync solely via a local folder or CLI), expand **Have your 24-word recovery phrase instead?** (or **Use 24-word recovery phrase** on mobile) and enter your 24 words to enroll the device locally.

## Revoke a lost or stolen device

If a laptop or phone is lost, stolen, or retired:

1. Open **Settings -> Devices** on desktop (or **Settings -> Security -> Manage devices** on mobile) on a trusted device.
2. Click **Revoke** next to the device you want to remove and confirm. Baluard rotates the vault keys so the revoked device cannot decrypt future updates.
3. **Rotate git credentials:** If the vault syncs through GitHub, GitLab, Bitbucket, or Codeberg, open your repository settings on that provider and remove the revoked device's deploy key or personal access token (PAT), then check **I have rotated the git credentials** in Baluard.

If desktop revocation fails, power users can run `baluard --direct device revoke <id>` from the CLI.

## Good to know

- Remote device approval requires both your **master password** and confirmation from an already-enrolled **Owner** device.
- Revoking a device stops it from reading future changes, but anything the device already synced while it had access could still be cached on its local disk until wiped. If a device was stolen while unlocked or with Quick Unlock active, change your most critical account passwords too.
- On a **Shared Space**, existing members can enroll their own additional devices without needing another admin approval.
