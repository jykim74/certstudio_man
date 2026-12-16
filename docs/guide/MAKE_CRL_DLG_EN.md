---
title: "Generate a CRL (Certificate Revocation List)"
description: "Generate a signed certificate revocation list (CRL) in CertStudio. Choose the CA, CRL profile and distribution point, then export or publish it."
---

# Make CRL

A **certificate revocation list (CRL)** tells other software which certificates must no longer be trusted. The CA signs the list. Use this dialog to create a new CRL from the certificates you have revoked.

Open it from **Tools > Make CRL** (`Shift+F9`), or right-click a CA in the tree and choose **Make CRL**.

![Make CRL dialog with CA certificate, CRL profile and revoked list](../images/make_crl_dlg.png)

## Before you start

- Have a [CRL profile](MAKE_CRL_PROFILE_DLG_EN.md). A new database includes one.
- [Revoke](REVOKE_CERT_DLG_EN.md) the certificates that should be on the list. An empty CRL is also valid and tells software that nothing is revoked.

## Create a CRL

1. Select the CA in the tree, then open the dialog. CertStudio fills in the CA for you.
2. Check **CA Name**. Click **Select** to choose another CA.
3. Next to **Profile name**, click **Select** and choose a CRL profile.
4. Choose the **CRLDP**.
5. Check the certificates in the **Revoked List** table.
6. Click **OK**.

The CRL appears in the **CRL** list of that CA.

## Fields

| Field | Description |
|---|---|
| **CA Name** | The CA that signs the CRL. The key details are shown below it. |
| **Profile name** | CRL profile with the validity period, hash and extensions. Click **View** to check it. |
| **Set to default** | Remember this profile for next time. |
| **CRLDP** | CRL distribution point: the address written in the certificates of this CA. |
| **Revoked List** | Certificates that will be on the CRL, with serial number, reason and date. |

## Choose the right CRLDP

Each certificate can contain the address where its CRL is found. CertStudio puts a revoked certificate on the CRL only when its address is the same as the selected **CRLDP**.

If your certificates use more than one address, make one CRL for each address.

## After you create a CRL

A CRL works only if other software can download it.

1. Right-click the CRL and choose **Publish CRL** (Pro) to send it to an [LDAP server](PUB_LDAP_DLG_EN.md), or **Export CRL** to save it and copy it to your web server.
2. Make a new CRL before the **Next Update** date, and each time you revoke an important certificate.

## Common problems

| Message or symptom | What to do |
|---|---|
| *No CRL profile available* | Create a [CRL profile](MAKE_CRL_PROFILE_DLG_EN.md). |
| *No items selected* | Click an item in the tree, then try again. |
| A revoked certificate is not in the table | Choose the **CRLDP** that is written in that certificate. Also check that the CA is correct. |
| *SM3 hash cannot be used in profiles* | Choose a profile with a SHA hash, or use an SM2 CA. |

## Related guides

- [View a CRL](CRL_INFO_DLG_EN.md)
- [OCSP Service](OCSP_SERVICE_DLG_EN.md), which answers status questions without a CRL
