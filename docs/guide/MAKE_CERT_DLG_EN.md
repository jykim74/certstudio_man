---
title: "Issue an X.509 Certificate (Self-Signed or CA)"
description: "Issue a self-signed root CA, sub CA or TLS server certificate in CertStudio. Choose a CSR, profile and CA, and fix common certificate errors."
---

# Make Certificate

Use this dialog to issue an X.509 certificate. You need three things: a **CSR** (who the certificate is for), a **profile** (what the certificate contains) and an **issuer** (who signs it).

Open it from **Tools > Make Certificate** (`Shift+F8`), or right-click an unused CSR or a CA and choose **Make Certificate**.

![Make certificate dialog with CSR, profile, subject DN and CA certificate](../images/make_cert_dlg.png)

## Before you start

- [Create a CSR](MAKE_REQ_DLG_EN.md), or import one with [Import Data](IMPORT_DLG_EN.md).
- Have a [certificate profile](MAKE_CERT_PROFILE_DLG_EN.md). A new database includes sample profiles.

## Create a root CA (self-signed)

A root CA signs its own certificate. Create one first if you do not have a CA.

1. Next to **Request Name**, click **Select** and choose the CSR of your root CA.
2. Next to **Profile name**, click **Select** and choose `ROOT_CA`.
3. Turn on **SelfSign**.
4. Click **OK**.

The new CA appears under **RootCA** in the tree.

## Issue a certificate with your CA

1. Select the CSR.
2. Select a profile, such as `SSL_Server`. Click **View** to check its settings.
3. Check the **SubjectDN**. Change it if needed.
4. Make sure **SelfSign** is off.
5. Under **Select a CA certificate for certificate issuance**, click **Select** and choose your CA.
6. Click **OK**.

The certificate appears in the **Certificate** list of that CA.

To create a sub CA, follow the same steps with the `SSL_CA` profile and the root CA as the issuer.

## Fields

| Field | Description |
|---|---|
| **Use CSR File** | Use a CSR from a file instead of the database. Click **Find** to choose it. |
| **Save to Request** | Also save the CSR from the file in the **CSR** list. |
| **Request Name** | The selected CSR, its number and its key. |
| **Profile name** | The selected certificate profile. |
| **SubjectDN** | Subject name written in the certificate. Click **Make DN** for help. |
| **SelfSign** | Sign with the CSR's own key. Used for root CAs. |
| **Name** (CA) | The CA certificate that signs the new certificate. |
| **Set to default** | Remember this profile or issuer for next time. |

!!! tip "Received a CSR from someone else?"
    Import it first with [Import Data](IMPORT_DLG_EN.md) (data type **Request(CSR)**), then select it here. This keeps the CSR in your database together with the certificate.

## Questions you may see

| Question | What it means |
|---|---|
| *Would you like to use this certificate for the TSP / OCSP / TLS server?* | The profile is made for a server. Choose **Yes** if you want to use the certificate in a CertStudio service. Only certificates marked this way appear when you set up a service. |
| *The CA certificate has expired. Continue?* | Other software will not trust the new certificate. Choose **No** and use a valid CA. |
| *The CA certificate has been revoked. Continue?* | Choose **No** unless you are testing. |
| *The CSR key algorithm differs from the signing key algorithm. Continue?* | For example, an RSA CA signs an ECDSA key. This is normal and usually safe to continue. |
| *The hash in the profile is not SM3...* | An SM2 key signs with the SM3 hash. Choose **Yes**. |

## Common problems

| Message | What to do |
|---|---|
| *There is no certificate profile* | Create a [certificate profile](MAKE_CERT_PROFILE_DLG_EN.md) first. |
| *CSR verification failed* | The CSR was changed or damaged. Ask for a new one. |
| *You cannot create a self-signed certificate from a CSR* | A CSR file does not contain the private key. Select a CSR from the database, or sign with a CA. |
| *SM3 hash cannot be used in profiles* | Choose a profile with SHA256 or another SHA hash. |

## After you issue a certificate

- Double-click it to [check the details](CERT_INFO_DLG_EN.md).
- Right-click it and choose **Export** to [save it to a file](EXPORT_DLG_EN.md).
- Right-click it and choose **Renew Certificate** (Pro) before it expires.
- [Revoke it](REVOKE_CERT_DLG_EN.md) if the key is lost or stolen.
