---
title: "View and Verify an X.509 Certificate"
description: "View X.509 certificate fields, extensions and the certificate path in CertStudio. Verify the signature, check revocation and validate the full chain."
---

# Certificate Information

This window shows everything inside a certificate: the owner, the CA, the validity period, the public key and the extensions. You can also check whether the certificate is valid.

To open it, double-click a certificate in the list, or right-click it and choose **View Certificate**. Many dialogs also open this window when you click **View**.

![Certificate information window with field list and detail value](../images/cert_info_dlg.png)

## Read the certificate

1. Open the **Information** tab.
2. Click a row in the table. The full value appears under **Detail Value**.
3. Use **Field List** to show only some of the fields.

If the certificate has expired, the title shows **Certificate [Expired]**.

### Field List choices

| Choice | Shows |
|---|---|
| **All** | Everything. |
| **Version1 Only** | Basic fields without extensions. |
| **Extension Only** | All extensions. |
| **Critical Extension Only** | Only extensions marked critical. |
| **Attribute Only** | The fingerprint. |

### Main fields

| Field | Meaning |
|---|---|
| **KID** | Key ID: a short value that identifies the public key. |
| **Version** | X.509 version. Most certificates are V3. |
| **Serial** | Number given by the CA. |
| **NotBefore / NotAfter** | Start and end of the validity period. |
| **IssuerName** | The CA that signed the certificate. |
| **SubjectName** | The owner of the certificate. |
| **PublicKey** | Key algorithm and size. Click it to see the key value. |
| **SigAlgorithm** | Algorithm the CA used to sign. |
| **Signature** | The CA's signature. |
| **FingerPrint** | SHA-1 hash of the whole certificate. Use it to compare two certificates. |

Extensions are listed after these fields. The icon next to the value shows whether the extension is critical or normal.

## Check the certificate path

The path is the line of certificates from the root CA down to this certificate.

1. Open the **Certificate Path** tab.
2. Click **Check**.
3. Read the result under **Certificate Status**.

| Result | Meaning |
|---|---|
| **Good** | The path is valid and the certificate is not revoked. |
| **Revoked** | The certificate was revoked. The reason and date are shown. |
| Another message | Something in the path is wrong, for example a certificate has expired. |

Double-click a CA in the tree to see its certificate.

## Buttons

| Button | What it does |
|---|---|
| **Export** | [Save the certificate](EXPORT_DLG_EN.md) or its public key to a file. |
| **View PubKey** | Show the [public key](PRI_KEY_INFO_DLG_EN.md) in detail. |
| **Verify Cert** | Check the signature with the certificate of the CA directly above it. |
| **Path Validation** | Check the whole path up to the root CA. |
| **Close** | Close the window. |

!!! note
    **Verify Cert** and **Path Validation** do not check whether the certificate is revoked. Use **Check** on the **Certificate Path** tab for that. It looks in your CertStudio database.

## Common problems

| Symptom | Reason |
|---|---|
| Verification fails for an imported certificate | CertStudio does not link imported certificates to their CA. Only a self-signed certificate can be verified here. |
| A check fails because of an expired certificate | Look at **NotAfter** of each certificate in the path, then [renew](MAKE_CERT_DLG_EN.md#after-you-issue-a-certificate) the expired one. |
| The exported file has no private key | **Export** in this window saves only the certificate. To include the private key, right-click the certificate in the main list and choose **Export**. |

## Related guides

- [Export Data](EXPORT_DLG_EN.md)
- [Revoke Certificate](REVOKE_CERT_DLG_EN.md)
- [CRL Information](CRL_INFO_DLG_EN.md)
