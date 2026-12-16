---
title: "Encrypt Private Keys with a Password"
description: "Protect the private keys in your CertStudio database with a password. Learn how to set, change and use the password, and why you should back up first."
---

# Set Private Key Password

Private keys are the most important data in your database. Anyone who has them can sign as you or as your CA. With **Set Passwd** you encrypt all private keys in the database with one password.

This feature needs a Pro license. Open it from **Data > Set Passwd** (`Ctrl+Alt+P`).

![Progress window for encrypting private keys, with Total, Current and Start](../images/set_pass_dlg.png)

## Before you start

1. Choose **File > Logout** and make a copy of the database file.
2. Keep the copy in a safe place. The keys in the copy are not encrypted.
3. Open the database again.

## Set the password

1. Choose **Data > Set Passwd**. The **Progress Status Window** opens, as shown above.
2. Check **Total**. It shows how many key pairs are in the database.
3. Click **Start**.
4. Enter the password in **Password** and again in **Confirm Password**, then click **OK**.
5. Wait until the bar is full and the message *Password set successfully* appears.
6. Click **Close**.

| Item | Description |
|---|---|
| **Total** | Number of key pairs in the database. |
| **Current** | Number of key pairs done so far. |
| **Start** | Ask for the password and start. |
| Progress bar | How much is finished. |
| **Close** | Close the window. |

If something goes wrong, the changes in the database are undone.

!!! warning "Do not lose the password"
    CertStudio asks for this password every time you open the database. Without it you cannot open the database or use the private keys. Keep it in a password manager or another safe place.

## Set a password for a new database

When you choose **File > New**, CertStudio asks about the password before it creates the file.

- Keep **Use password** turned on and enter a password twice. This is recommended.
- Turn it off to store private keys without encryption. This is not secure.

In the Lite edition the password is not used, so private keys are stored without encryption.

## Change the password

1. Make a new copy of the database file first, as described in [Before you start](#before-you-start).
2. Choose **Data > Change Passwd** (`Ctrl+Alt+C`).
3. Click **Start**.
4. Enter your current password.
5. Enter the new password twice and click **OK**.
6. Wait for the message *Password changed successfully*, then click **Close**.

Old copies of the database still use the old password.

## Good to know

- New and imported private keys are encrypted automatically after you set a password.
- Keys in an HSM are skipped, because the HSM protects them.
- The password protects private keys only. Certificates, CSRs and user data are not encrypted.
- This password is not the password of PFX files or of the remote database.

## Tips for a strong password

- Use at least 12 characters.
- Do not use a name, a date or a password from another service.
- Several random words together are strong and easy to remember.

## Common problems

| Message | What to do |
|---|---|
| *Database is not open* | Open a database first. |
| *There is no license* | This feature needs a Pro license. See [License Information](LCN_INFO_DLG_EN.md). |
| *Private keys are already encrypted.* | A password is already set. Use **Change Passwd**. |
| *Private keys are not encrypted.* | There is no password yet. Use **Set Passwd**. |
| *Passwords do not match* | Enter the same password in both fields. |

## Related guides

- [New Key Pair](NEW_KEY_DLG_EN.md)
- [Export Data](EXPORT_DLG_EN.md)
