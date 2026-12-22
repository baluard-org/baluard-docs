+++
title = "Your 24-word recovery phrase"
description = "Why your 24-word recovery phrase matters, how it protects your vault, and how to store it safely for as long as you use the vault."
weight = 6
template = "page.html"
aliases = ["introduction/recovery-phrase", "introduction/vault/recovery-phrase"]

[extra]
+++

Write your 24 words by hand on paper, keep two copies in two separate physical places, and never store them on a connected device.

When you create a new vault in Baluard, the app generates a **24-word recovery phrase** (for example: *apple, river, lantern, ...*). Those 24 words are the master key to your vault in an emergency. Store them safely for as long as you use the vault.

## Why it matters

Baluard has no central server and no user accounts. Nobody at Baluard can reset your access or recover your data for you. On a fresh install, your 24-word phrase re-opens the vault and lets you set a **new master password** without the old password. See [Recover a vault without your password](@/vault/recover-without-password.md) for the step-by-step flow.

The phrase opens the vault, but it does not replace the vault copy itself. You still need the vault folder on your device (cloned from your git provider or copied from a backup) before you can recover.

If your laptop is stolen, your phone breaks, or you forget your master password, your 24-word recovery phrase is the only way back in. Without it, your encrypted data stays locked permanently.

## Why the phrase is a master key

In normal daily use, your vault is protected by two things:

1. **Your master password** (something you know).
2. **Your device key** (something your enrolled device holds).

Your 24-word recovery phrase is **not** a second factor on top of your password. It is a spare master key that replaces both your password and your device key during recovery. Anyone who gets your 24-word phrase and a copy of your vault folder can open your vault and set a new master password.

## Storage options, ranked from best to worst

Treat your 24-word phrase like the deed to your house or a spare key to a safe. Choose a medium that survives fire, water, and decades without needing software or power.

1. **Stamped or engraved metal plate (best durability):** Stainless steel or titanium seed plates survive house fires, floods, and decades of storage with no power or software. Stamp or engrave the plate yourself; never buy pre-stamped plates or send your words to a third party. A single plate is still a single point of failure, so keep a second plate in another location or pair one plate with a paper copy elsewhere.
2. **Handwritten paper in two separate locations (best balance for most people):** Write the 24 words by hand on acid-free paper using a pencil or archival pigment ink. Seal each copy in a waterproof, tamper-evident sleeve. Store one copy in a home fireproof safe and the second in a separate physical location, such as a trusted relative's home or a bank safe deposit box.
3. **Encrypted USB flash drive (secondary copy only):** Use a flash drive only as a backup to paper, never as your only copy. Unpowered flash memory can lose data after a few years without power, and cheap USB controllers can fail without warning. If you use one, encrypt the drive and test it every 2 to 3 years. Never save a plaintext PDF or TXT file on a flash drive.
4. **Cloud storage, notes apps, or photos (do not use):** Never save your 24 words in iCloud, Google Drive, email, chat messages, notes apps, or screenshots. Phone galleries sync to cloud backups and run automatic text indexing (OCR).

## Why storing the phrase in a separate biometric or cloud app fails

If you store the 24 words in a separate app locked with Face ID, Touch ID, or cloud sync so you do not have to manage paper, that approach fails in three ways:

- **Same device, same fate:** A recovery phrase exists to rescue you when your device is lost, stolen, or broken. Storing it on the same phone or laptop as Baluard means one lost device destroys access to both.
- **Biometrics are not a backup key:** OS biometrics unlock a local hardware chip and usually fall back to your device PIN or passcode. Anyone who learns your phone PIN can often open the app, and a hardware-bound biometric key cannot move to a new device after a loss.
- **The cloud encryption paradox:** If a cloud-synced file is encrypted with a key stored in your Apple or Google account, an attacker who takes over that account can get both the file and the key (unless you use end-to-end encrypted cloud backup with its own separate recovery key). If it is encrypted with a new password, you now have another password you could forget.

## Best practices to follow

- **Write by hand instead of printing:** Network printers and operating system print spoolers can cache printed pages. If you use Baluard's TXT or PDF download option, print it offline, then delete the file and empty your trash immediately. Never leave that unencrypted file in Downloads, Desktop, or a cloud-synced folder.
- **Write the words in exact English lowercase order:** Even if you use Baluard in another language, recovery words are always English. Complete the **Prove you wrote it down** check at vault creation, and re-read your written copy against the screen before sealing it.
- **Label each copy by vault, without the password:** Each vault has its own 24-word phrase; Family Spaces and any Space with a recovery kit enabled have a separate Space Recovery Kit phrase. Write the vault name on the paper or sleeve so you do not mix phrases up, but never write your master password on the same sheet.
- **Use two full copies, not a 12+12 split:** Never write words 1 to 12 in one place and words 13 to 24 in another. That naive split has zero redundancy: if either half is lost or destroyed, recovery is permanently impossible. Keep full copies in two locations you control or trust. Two copies double the places someone could find them, and a tamper-evident sleeve only warns you after the fact.
- **Plan for heirs without sharing the words:** Do not hand your 24-word phrase to family members for inheritance. Use [Legacy Contact](@/vault/legacy-contact.md) to give a trusted person a read-only kit that opens only after you stop unlocking your vault.
- **Watch out for scams:** Nobody from Baluard will ever ask for your 24 words. Never type them into a website, form, chat, AI assistant, or support ticket.

## If you think your phrase leaked

If a tamper-evident seal is broken, a copy goes missing, or you suspect someone saw your words:

1. Open **Settings -> General & Security** and click **Replace phrase** under **Recovery phrase** right away. The old 24 words stop working for future recovery immediately.
2. Check your [Device management](@/vault/device-management.md) list and revoke any device you do not recognize. Replacing the phrase does not automatically remove devices that were already enrolled.
3. Change your master password if you think it may also be exposed.
4. Write down and store the new 24 words following the steps above.

## When you will need it

You do not need the 24-word phrase for everyday use; your devices unlock with your master password. You will only need it when:

- All of your enrolled devices are lost, broken, or wiped at the same time.
- You forgot your master password and need to recover your vault on a device.
- You are setting up a new device without an existing device nearby to approve it (when your vault's enrollment policy allows phrase recovery; see [Device management](@/vault/device-management.md) for device approval).

Keep it safe, keep it offline, and keep it for as long as you use the vault.
