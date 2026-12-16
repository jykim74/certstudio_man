---
title: "CertStudio License: Free License, Activate and Renew"
description: "Check your CertStudio license, get a free license, activate Pro with a license key or file, and renew or remove a license. Step-by-step guide."
---

# License Information

CertStudio runs as **Lite** without a license and as **Pro** with a valid license. Use this dialog to check your license, add a new one or renew it.

Open it from **Help > License Information**.

![License Information dialog with issue date, expiration date and license key](../images/lcn_info_dlg.png)

## Check your license

The **Current License** tab shows:

| Field | Description |
|---|---|
| **Email** | Owner of the license. |
| **Issue Date** | When the license was issued. |
| **Expiration Date** | When the license ends. After this date CertStudio runs as Lite. |

The **Message** tab shows your edition and notices. In Lite you can turn on **Don't show this message again for now** to hide the start message for about a week.

## Get a free license

1. Enter your address in **Email**.
2. Click **Free License**.
3. Confirm the question.
4. Restart CertStudio when asked.

**Free License** is shown only when you do not have a valid license. You need an internet connection.

## Add a license with a key

1. If you do not have a key, click **License Request**. The registration page opens in your web browser.
2. Enter the **Email** you registered and the **License Key**.
3. Click **Get**.
4. Restart CertStudio when asked.

## Add a license from a file

Use this if the computer has no internet connection.

1. Turn on **Use License File**. The **Get** button changes to **Find**.
2. Click **Find** and choose the license file.
3. Restart CertStudio when asked.

!!! note
    A license belongs to one computer. A file made for another computer does not work.

## Renew or remove a license

- **Update License** renews your current license over the internet. It is shown only when you have a valid license.
- **Remove** deletes an expired or invalid license. It does not change your database.

## What is different in Pro?

Pro adds all key algorithms, LDAP publishing, private key encryption, certificate renewal, HSM support and the TSP, OCSP, CA and ACME services. See the [comparison of Lite and Pro](MAINWINDOW_EN.md#lite-and-pro).

## Information sent to the license server

When you request, get or renew a license, CertStudio sends your email address, the license key if there is one, an ID of your computer, and the CertStudio and operating system versions. Your keys and certificates are not part of this request.

## Common problems

| Message | What to do |
|---|---|
| *Please enter an email* or *Please enter a license key* | Fill in both fields. |
| *failed to get license* | Check the email, the key and your internet connection. |
| *The license is invalid* | The license has expired or was made for another computer or product. |
| *Your current license is valid longer than the new one.* | You do not need the new license. Keep the one you have. |
| CertStudio still shows Lite | Restart CertStudio. |

## Related guides

- [Main window](MAINWINDOW_EN.md)
- [Settings](SETTINGS_DLG_EN.md)
