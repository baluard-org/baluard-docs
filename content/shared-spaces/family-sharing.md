+++
title = "Family sharing"
description = "One shared household vault for guardians, partners, and children, with separate visibility for shared and private items."
weight = 1
template = "page.html"

[extra]
+++

A **Family Space** gives your household one shared vault without forcing everyone to see everything. Streaming accounts, Wi-Fi passwords, and utility bills live in one place, while sensitive guardian records stay hidden from children.

**Heads up: everyone in this Space needs an account on the same git provider for this vault.**

## How to set up a Family Space

When you first install Baluard on desktop or mobile, onboarding creates a **personal vault** right away. You do not have to decide about family sharing during initial setup.

When you are ready to share with your household, open **Settings -> Space** on desktop or mobile and pick one of two options:

### 1. Create a new Family Space (Recommended)

Click or tap **Create Family Space** to start a separate, dedicated Family vault alongside your personal vault.

- Baluard creates the new Space with a **Shared** folder, a **Guardians** group, and its own 24-word **Space Recovery Kit**.
- Your personal vault stays completely private to you, and both vaults appear together in your **merged view** for search and autofill.
- Save the 24-word recovery phrase and the Space Recovery Kit offline before inviting anyone.

### 2. Convert your current personal vault to Family

If you already put household logins in your personal vault and want to share that vault in place, choose **Convert this vault to Family** in **Settings -> Space**.

**Warning: converting a personal vault to Family is one-way and cannot be undone.**

- It turns on team mode, so future non-admin members only see shared folders you grant them.
- It creates a **Shared** folder and **Guardians** group, and enables a 24-word **Space Recovery Kit** (newer vaults keep their existing recovery phrase; older vaults without one generate a new kit phrase shown once).
- Existing items stay in the vault and remain merged in your personal view by default.
- Baluard asks you to type `family` to confirm before converting.
- Pair Spaces and Organization Spaces cannot be converted to Family.

On the command line, `baluard init --family` creates a Family Space directly, or `baluard space set-purpose family` sets it on an empty vault.

## How a Family Space is organized

- **Guardians (Admins):** Adults who manage the Space, invite or remove members, approve member joins, and can access all folders, including guardian-only ones.
- **Children and other members (Editors or Viewers):** Members who see the **Shared** folder plus any personal folder created for them, without seeing guardian-only items (like household finances or tax logins). Children can also be marked with the **Minor** flag, which prevents them from claiming ownership, holding admin rank, or approving governance actions. Keep the recovery kit phrase with the guardians.
- **Protected `Shared` folder:** Created automatically for everyday household logins so everyone in the family has what they need.

## Inviting family members and everyday use

1. **Connect sync on the Family Space:** Set up sync with a private repository on your [git provider](@/sync/git-providers.md) (for example, GitHub, GitLab, Bitbucket, or Codeberg) and add each family member's account to that repository.
2. **Have each person set up Baluard:** Every family member creates their own personal vault on their own device with their own master password and unlock method. There is no shared master password to pass around.
3. **Send an invite code:** Generate a short invite code in Space settings. When a family member enters the code on their device, their join is approved automatically (or by an admin if manual approval is enabled).
4. **Use merged view:** Once joined, your personal vault and your Family Space appear together in search and autofill, so you do not have to switch vaults back and forth.

## Lost devices and emergencies

- **Stolen phone or tablet:** An admin can revoke the lost device, replace the member's access, and rotate keys on affected folders so the lost device cannot decrypt future updates.
- **Space Recovery Kit:** A Family Space has no shared master password. Instead, the **Space Recovery Kit** generates a dedicated 24-word offline phrase for that Space. Store it safely offline (just like important family papers): emergency recovery requires both this kit phrase and read access to the Space's Git repository.
- **Reissue after departure:** If a guardian leaves or is demoted, Baluard automatically reissues the Space Recovery Kit with a new 24-word phrase. The old phrase stops working, so guardians must write down the new one.

## Good to know

Admins can see everything in the Family Space, while non-admin members only decrypt the folders granted to them. Remember that anyone who could previously view a password could have copied it. If someone leaves the household and should no longer have access, change the shared account passwords too.
