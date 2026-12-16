---
title: "Import Keys, CSR, Certificates, CRL and PFX"
description: "Import private keys, encrypted PKCS#8 keys, CSRs, certificates, CRLs and PFX (PKCS#12) files into CertStudio from a file or pasted text."
---

# Import Data

Use this dialog to bring existing PKI data into your database. You can import private keys, CSRs, certificates, CRLs and PFX files.

Open it from **Data > Import data** (`Ctrl+Alt+I`).

![Import data dialog importing a private key from a file](../images/import_dlg.png)

## Import a file

1. Choose the **Data Type**.
2. Enter a **Name** if the field is active.
3. Enter the **Password** if the field is active.
4. Keep **Use File** turned on.
5. Click **Find** and choose the file. You can also drag the file onto the dialog.
6. Click **OK**.

CertStudio then opens the list that contains the new data.

## Data types

| Data Type | What it is | Common file extensions | Where it goes |
|---|---|---|---|
| **PrivateKey** | Private key without a password | `.pem`, `.der`, `.pk8` | **KeyPair** |
| **Encrypted PrivateKey** | PKCS#8 key with a password | `.key`, `.der` | **KeyPair** |
| **Request(CSR)** | Certificate signing request | `.csr`, `.der` | **CSR** |
| **Certificate** | X.509 certificate | `.crt`, `.cer`, `.pem` | **Imported Certificate** |
| **CRL** | Certificate revocation list | `.crl` | **Imported CRL** |
| **PFX** | Certificate and private key together (PKCS#12) | `.pfx`, `.p12` | **Imported Certificate** and **KeyPair** |

The file extension does not decide the type. Choose the **Data Type** that matches what is inside the file.

## Paste a value instead of a file

1. Turn off **Use File**.
2. Choose the **Value Type**: **Hex** or **Base64**.
3. Paste the value in the box. The length is shown on the right.
4. Click **OK**.

## Fields

| Field | Description |
|---|---|
| **Name** | Name in the database. Not used for certificates and CRLs. |
| **Password** | Password of the file. Needed for **Encrypted PrivateKey** and **PFX**. |
| **Use File** | Turn on to read a file. Turn off to paste a value. |
| **To PKCS11** | Also store the private key in your HSM. Needs PKCS#11 in [Settings](SETTINGS_DLG_EN.md). |

## Good to know

- For private keys, CertStudio works out the public key for you.
- If you set a [private key password](SET_PASS_DLG_EN.md), imported keys are encrypted with it.
- Importing a CA certificate does not let you issue certificates with it. Only CAs created in CertStudio appear under **RootCA** and can be selected as an issuer.
- The Lite edition imports RSA keys only.

## Common problems

| Message | What to do |
|---|---|
| *Please enter a password* | The selected data type needs the file's password. |
| *Private key decryption failed* | Check the password. Also check that the file really is an encrypted key. |
| *import failed* | The **Data Type** does not match the file, or the file is damaged. |
| *The lite version supports only the RSA algorithm* | A Pro license is needed for other keys. |

## Related guides

- [Get Data from URI](GET_URI_DLG_EN.md), to download a certificate or CRL
- [Export Data](EXPORT_DLG_EN.md)
- [Make Certificate](MAKE_CERT_DLG_EN.md), to sign an imported CSR
