---
title: "View a CSR and Check Its Signature"
description: "View the contents of a certificate signing request (CSR) in CertStudio. Check the subject, public key, signature and extensions before you sign it."
---

# CSR Information

This window shows what is inside a certificate signing request (CSR). Use it to check a CSR before you issue a certificate, especially if you received the CSR from someone else.

To open it, select **CSR** in the tree and double-click a CSR, or right-click it and choose **View CSR**.

![CSR Information window with subject name, public key and signature fields](../images/csr_info_dlg.png)

## Read the CSR

Click a row in **Field List**. The full value appears under **Detail Value**.

| Field | Meaning |
|---|---|
| **KID** | Key ID: a short value that identifies the public key. |
| **Version** | CSR version. It is normally V1. |
| **SubjectName** | Who the certificate is for. |
| **Verify** | Result of the signature check. See below. |
| **PublicKey** | Key algorithm and size. Click it to see the key value. |
| **SigAlgorithm** | Algorithm used to sign the CSR. |
| **Signature** | Signature made with the owner's private key. |
| **Challenge** | Challenge password, if there is one. |
| **UnstructuredName** | Extra name, if there is one. |
| Extensions | Extensions asked for in the CSR, if any. |

### What the Verify field tells you

- **Verify**: the signature is correct. The sender has the private key, and the CSR was not changed.
- **No verify**: the signature is wrong. Do not use this CSR. Ask for a new one.

## Check list before you sign

1. **Verify** shows `Verify`.
2. **SubjectName** is the right person, server or company.
3. **PublicKey** is strong enough, for example RSA 2048 or more.
4. The extensions contain only names that the sender is allowed to use.

!!! warning
    A correct signature does not prove who sent the CSR. Confirm the sender in another way, such as a phone call.

## Buttons

| Button | What it does |
|---|---|
| **Export** | [Save the CSR](EXPORT_DLG_EN.md) or its public key to a file. |
| **View PubKey** | Show the [public key](PRI_KEY_INFO_DLG_EN.md) in detail. |
| **Close** | Close the window. |

## Next step

To issue a certificate, right-click the CSR in the list and choose **Make Certificate**. See [Make Certificate](MAKE_CERT_DLG_EN.md).

## Related guides

- [Make Request](MAKE_REQ_DLG_EN.md)
- [Import Data](IMPORT_DLG_EN.md)
