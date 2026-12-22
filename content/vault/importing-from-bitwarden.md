+++
title = "Import from Bitwarden"
description = "Move your Bitwarden vault to Baluard: export a plaintext .json, back up attachments, import, and re-attach your files."
weight = 4
template = "page.html"
aliases = ["introduction/importing-from-bitwarden", "introduction/vault/importing-from-bitwarden"]

[extra]
+++

Baluard imports the Bitwarden `.json` plaintext export: logins with URIs and match detection, TOTP seeds, notes, cards, identities, secure notes, SSH keys, custom fields, password history, favorites, and folders. Bitwarden JSON exports include each passkey's private key when the credential has one, and Baluard imports it so the passkey can sign. A credential with no usable P-256 private key stays view-only and cannot sign; register it again with the site.

Encrypted Bitwarden exports (`.json (Encrypted)` and the mobile password-protected form) do not work. The import reads plaintext only. Bitwarden's `.csv` export also imports (`bw-csv`), but it is lossier, so prefer the `.json`. The same import dialog also accepts Chrome CSV, Firefox CSV, LastPass CSV, 1Password (1PUX or CSV), and KeePass XML.

## Export from Bitwarden

The export contains everything in your vault in readable form, so treat the file with care: never send it by email or chat, and delete it when you are done.

From the [Bitwarden web app](https://vault.bitwarden.com):

1. Select Tools, then Export.
2. Under Export from, select My vault.
3. Under File format, select `.json` (the plaintext one, not `.json (Encrypted)`).
4. Select Export and confirm with your master password.

From the command line, run `bw sync` first, then:

```sh
bw export --format json --output bitwarden.json
```

The CLI defaults to `.csv`, so the `--format json` flag matters.

## Back up your attachments first

Bitwarden attachments are not inside the `.json` export. Export them separately, or they stay behind.

From the same Export screen, run a second export with the `.zip (with attachments)` format. Unzip it somewhere safe and keep it until every attachment is re-attached in Baluard. The zip also carries a copy of the vault `.json`, so the folder works as a full pre-migration backup on its own.

## Import into Baluard

Import is available in the app and from the CLI. Unlock your vault first, then:

**Desktop (Windows, macOS, Linux):** open **Settings -> Backup & Data**, find the **Import / Export** section, and under **Import Vault Data** choose Bitwarden JSON from the source dropdown. Select Import and pick the exported `.json` file. A summary tells you how many entries landed, and they appear in your vault right away.

**Mobile (Android and iOS):** open **Settings -> Data**. Tap **Import entries**, choose Bitwarden JSON, and pick the exported file.

The import maps logins with URIs and match detection, TOTP seeds, notes, cards, identities, secure notes, SSH keys, custom fields, password history, favorites, and folders. Passkeys with an exported private key arrive ready to sign; metadata-only passkeys stay view-only.

Prefer the terminal? `baluard import bw-json bitwarden.json` against an unlocked vault does the same thing.

## Re-attach your files

Open the unzipped attachment backup and add the files back by hand, one entry at a time. Match them to entries by name; Bitwarden stores attachments per item, and the `.json` keeps the item names intact.

## Delete the export

The plaintext `.json` and the unzipped attachment folder hold every secret you own in readable form. Delete both when the migration is done, and empty the trash of your file manager so the file is really gone. Keep the zip only if you want a long-term Bitwarden-format backup; it is as sensitive as the vault itself.

Check a few imported entries in Baluard before deleting the export: URIs, TOTP seeds, and custom fields are worth a look.
