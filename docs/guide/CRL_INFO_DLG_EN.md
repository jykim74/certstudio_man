---
title: "View and Verify a CRL (Certificate Revocation List)"
description: "View CRL dates, extensions and revoked certificates in CertStudio. Verify the CRL signature and learn how to tell when a CRL has expired."
---

# CRL Information

This window shows the contents of a certificate revocation list (CRL): who signed it, how long it is valid and which certificates are revoked.

To open it, select a **CRL** item in the tree and double-click a CRL, or right-click it and choose **View CRL**.

![CRL information window with version, issuer, update dates and extensions](../images/crl_info_dlg.png)

## CRL tab

Click a row to see the full value in the box below the table.

| Field | Meaning |
|---|---|
| **Version** | V1 or V2. CRLs with extensions are V2. |
| **IssuerName** | The CA that signed the CRL. |
| **ThisUpdate** | When the CRL was made. |
| **NextUpdate** | When a new CRL is expected. After this time the CRL is expired. |
| **SignAlgorithm** | Algorithm used to sign the CRL. |
| **Signature** | The CA's signature. |
| Extensions | For example `authorityKeyIdentifier`, `crlNumber` or `issuingDistributionPoint`. |
| **FingerPrint** | SHA-1 hash of the whole CRL. |

The icon next to an extension shows whether it is critical or normal.

!!! warning "Is the title marked [Expired]?"
    The **NextUpdate** time has passed. Other software may reject certificates from this CA until you [make a new CRL](MAKE_CRL_DLG_EN.md) and publish it.

## Revoke tab

The upper table lists every revoked certificate.

| Column | Meaning |
|---|---|
| **Serial** | Serial number of the revoked certificate. |
| **RevokedDate** | When it was revoked. |

Click a row to see its details in the lower table, including the reason if the CRL contains one.

To find out whether a certificate is revoked, open the [certificate](CERT_INFO_DLG_EN.md), note its **Serial** and look for the same number here.

## Buttons

| Button | What it does |
|---|---|
| **Export** | [Save the CRL](EXPORT_DLG_EN.md) in PEM or DER format. |
| **Verify CRL** | Check the signature with the CA certificate in your database. |
| **Close** | Close the window. |

## Common problems

| Message or symptom | Reason |
|---|---|
| *No CRL information available* after **Verify CRL** | The CRL was imported. It is not linked to a CA in your database, so it cannot be verified here. |
| *CRL Verification failed* | The CRL was not signed by this CA, or it was changed. |
| The **Revoke** tab is empty | No certificates are revoked in this CRL. This is normal. |

## Related guides

- [Make CRL](MAKE_CRL_DLG_EN.md)
- [Revoke Certificate](REVOKE_CERT_DLG_EN.md)
- [Publish to LDAP](PUB_LDAP_DLG_EN.md)
