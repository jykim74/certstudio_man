---
title: "Export Certificates and Keys to PEM, DER, PFX"
description: "Export certificates, private keys, CSRs and CRLs from CertStudio to PEM, DER, PFX (PKCS#12), PKCS#8 and certificate chain files. Formats explained."
---

# Export Data

Use this dialog to save a certificate, key, CSR or CRL to a file, so that you can use it in a web server, a browser or another program.

![Export data dialog saving a certificate and private key as a PFX file](../images/export_dlg.png)

## Open the dialog

Right-click a record in the list of the main window:

| Record | Command |
|---|---|
| Certificate you issued | **Export** (certificate and private key) |
| Imported certificate | **Export Certificate** |
| Key pair | **Export PublicKey** or **Export PrivateKey** |
| CSR | **Export Request** |
| CRL | **Export CRL** |

You can also click **Export** in a viewer, such as [Certificate Information](CERT_INFO_DLG_EN.md).

## Save to a file

1. Choose the **Export Format**. The box below it explains the format.
2. Check the **Save Path**. Click **Find** to choose another folder or name.
3. Click **OK**.
4. For PFX and encrypted keys, enter a new password for the file.

## Which format do I need?

| You want to | Choose |
|---|---|
| Move a certificate with its key to Windows, or back it up | **PKCS12 (\*.pfx)** |
| Set up Apache or Nginx | **PEM Full Chain** for the certificate and **PEM private** for the key |
| Give your certificate to someone | **PEM certificate (\*.crt)** |
| Send a request to a CA | **PEM CSR (\*.csr)** |
| Put a CRL on a web server | **DER CRL (\*.der)** |
| Keep a private key safely | **PEM PKCS8 Encrypt (\*.key)** |

**PEM** is text that starts with `-----BEGIN`. **DER** is the same data in binary form. If you are not sure, choose PEM.

## All formats

The list shows only the formats that fit the selected record.

| Format | Contents | Password |
|---|---|---|
| **PKCS12 (\*.pfx)** | Certificate and private key | Yes |
| **PEM / DER certificate** | Certificate only | No |
| **PEM / DER PKCS8 Encrypt** | Encrypted private key | Yes |
| **PEM / DER private** | Private key without encryption | No |
| **PEM / DER PKCS8 Info** | Private key in PKCS#8 form without encryption | No |
| **PEM / DER public** | Public key only | No |
| **PEM Chain** | The CA certificates above the certificate | No |
| **PEM Full Chain** | The CA certificates and the certificate itself | No |
| **PEM / DER CSR** | Certificate signing request | No |
| **PEM / DER CRL** | Certificate revocation list | No |

!!! warning "Protect private key files"
    Anyone can use a private key file that has no password. Choose **PKCS12** or **PKCS8 Encrypt** when you can, use a strong password, and never send the file and the password together.

## Certificate order in chain files

Chain files start with the root CA and end with the certificate closest to yours. Some servers, such as Nginx, need the server certificate **first**. If your server does not accept the file, open it in a text editor and move the last certificate block to the top.

## Password encryption method

Choose the encryption for PFX and PKCS#8 files in **Settings > Base > PKCS8 PKCS12 encryption method**. The default is `AES-128-CBC`. If an old program cannot open your PFX file, try `PBE-SHA1-3DES`. It is weaker, so use it only when you must.

## Common problems

| Message or symptom | What to do |
|---|---|
| *The file already exists. Do you want to overwrite it?* | Choose **No** and change the file name if you want to keep the old file. |
| *failed to export* | Check that you can write to the folder. Remove characters such as `/` or `*` from the file name. |
| *The lite version supports only the RSA algorithm* | A Pro license is needed for other keys. |
| The key is in an HSM | The private key cannot be taken out of the HSM. Export the certificate only. |

## Related guides

- [Import Data](IMPORT_DLG_EN.md)
- [Publish to LDAP](PUB_LDAP_DLG_EN.md)
- [Settings](SETTINGS_DLG_EN.md)
