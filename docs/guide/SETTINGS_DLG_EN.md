---
title: "CertStudio Settings: Defaults, PKCS#11 HSM and Language"
description: "Change CertStudio settings: default hash and curve, font, language, private key display, encryption method and PKCS#11 HSM setup, explained simply."
---

# Settings

Use Settings to choose default values, the language and the font, and to connect a hardware security module (HSM).

Open it from **Help > Settings**.

![Settings dialog showing the Base tab with LDAP and default options](../images/settings_dlg.png)

## Change a setting

1. Open the **Base** or **Advanced** tab.
2. Change the values.
3. Click **OK** to save, or **Cancel** to leave without saving.

Some settings need a restart. They are marked below.

## Base tab

| Setting | Description |
|---|---|
| **Check for updates automatically** | Look for a new version of CertStudio. Shown only if your version supports it. |
| **LDAP Host / LDAP Port** (Pro) | Address of your LDAP server. The usual port is `389`. |
| **BaseDN** (Pro) | The common ending of your DNs, such as `O=Example,C=KR`. CertStudio adds it when you select a key for a [CSR](MAKE_REQ_DLG_EN.md). |
| **ListCount** | Rows on each page of a list: 10 to 30. The default is 15. |
| **Use log tab at startup** (Pro) | Turn on the **Log** tab in the main window. |
| **Default Hash** | Hash selected first in new CSRs and profiles. `SHA256` is a good choice. |
| **Default ECCParam** (Pro) | Curve selected first for new ECDSA keys. |
| **Font Family** | Font used in CertStudio. Restart required. A fixed-width font, such as Consolas, makes hex values easier to read. |
| **PKCS8 PKCS12 encryption method** | Encryption used when you [export](EXPORT_DLG_EN.md) a PFX file or an encrypted key. |
| **Save Remote Information** (Pro) | Remember the last [remote database](REMOTE_DB_DLG_EN.md), without the password. |

### Which encryption method?

| Method | Use it when |
|---|---|
| `AES-128-CBC` (default), `AES-256-CBC` | For normal use. |
| `ARIA-128-CBC`, `ARIA-256-CBC` | You need the Korean standard. The other program must support it too. |
| `PBE-SHA1-3DES`, `PBE-SHA1-2DES` | An old program cannot open the file. These are weak. |

## Advanced tab

| Setting | Description |
|---|---|
| **Language** | English, Korean, Japanese, Chinese, German or Spanish. Restart required. |
| **Show private key value** | Show the secret values in the [key viewer](PRI_KEY_INFO_DLG_EN.md) instead of `[hidden]`. Keep it off for safety. |
| **Use fixed-width hex view** | Number of characters in each line of hex text: 8, 16, 32, 64 or 80. Leave it empty for no fixed width. |
| **Use PKCS11** (Pro) | Use an HSM or a security token. See below. |

## Set up an HSM (PKCS#11)

An HSM is a device that keeps private keys safe. The key never leaves the device.

1. Install the driver of your HSM. It includes a PKCS#11 library file.
2. Open the **Advanced** tab and turn on **Use PKCS11**.
3. Next to **Library Path**, click **Find** and choose the library file. It ends in `.dll` on Windows, `.dylib` or `.so` on macOS, and `.so` on Linux.
4. Enter the **Slot Index**. The first slot is `0`.
5. Enter the **PIN** of the token.
6. Click **OK**.

To test it, open [New Key Pair](NEW_KEY_DLG_EN.md). **To PKCS#11** should now be active.

!!! warning
    The PIN is saved in the CertStudio settings on this computer. Use this option only on a computer you trust, and lock the screen when you leave.

## Go back to the original settings

Click **Restore defaults**, confirm the question and restart CertStudio. Your database is not changed.

## Common problems

| Symptom | What to do |
|---|---|
| A setting is gray | It needs a Pro license. See [License Information](LCN_INFO_DLG_EN.md). |
| **To PKCS#11** is still gray | Check the library path. The library must match your system, for example 64-bit. |
| The language did not change | Restart CertStudio. |
