---
title: "Create a CRL Profile with CRL Extensions"
description: "Create reusable CRL profiles in CertStudio. Set the CRL validity period, CRL number, authority key identifier and issuing distribution point."
---

# Make CRL Profile

A **certificate revocation list (CRL)** is a signed list of certificates that must no longer be trusted. A **CRL profile** is a template that stores the CRL's validity period, hash and extensions. You need at least one CRL profile to [make a CRL](MAKE_CRL_DLG_EN.md).

Open it from **Tools > Make CRL Profile** (`Shift+F7`).

![Make CRL profile dialog showing the CRL period and extensions](../images/make_crl_profile_dlg.png)

## Create a CRL profile

1. Enter a **CRL Profile Name**.
2. Keep the **Version** at **V2**. Extensions need V2.
3. Choose the **Signature Hash**.
4. Keep **Start from now** turned on and enter the **Valid Period**.
5. Open the **Extend** tab and turn on the extensions you need.
6. Click **OK**.

!!! tip
    A new database already has a profile named `CRL Profile`. It is valid for 10 days and contains a sample LDAP address. Copy it and change the address to your own.

## Base tab

| Field | Description |
|---|---|
| **CRL Profile Name** | Name of the profile. Required. |
| **Version** | **V1** or **V2**. Use **V2**. |
| **Signature Hash** | Hash used to sign the CRL. |
| **Start from now** | The CRL starts when you create it. |
| **Valid Period** | How long the CRL is valid, in days, months or years. The default is 10 days. |
| **This Update / Next Update** | Fixed start and end dates. Available when **Start from now** is off. |
| **Extensions** | Add your own extension by OID and hex value. |

### How long should a CRL be valid?

After **Next Update**, software treats the CRL as expired and may reject your certificates. Make a new CRL before that date. A short period gives users fresh information. A long period means less work. Many test setups use 7 to 30 days.

## Extend tab

Turn on the check box in a group title to use that extension.

| Extension | Description |
|---|---|
| **CRL number** | A number that grows with each CRL, so software knows which one is newer. Use **Auto** to let CertStudio set it. |
| **Authority Key Identifier** | ID of the CA's key. You can also add the issuer name and serial number of the CA certificate. |
| **Issuing Distribution Point** | The address where this CRL is published. Enter a URI and click **Add**. |
| **Issuer Alternative Name** | Other names of the CA: URI, email or DNS. |

**CRL number** and **Authority Key Identifier** are recommended for every CRL.

!!! note
    If you use **Issuing Distribution Point**, the address should be the same as the **CRLDP** address in your certificates. If they do not match, some software ignores the CRL.

## Edit or copy a profile

Select **CRL Profile** in the tree and right-click a profile to view, edit, copy or delete it.

## Common problems

| Message | What to do |
|---|---|
| *Enter a name* | Fill in **CRL Profile Name**. |
| *Enter Issuing Distribution Point value* | Type the URI before you click **Add**. |
| *Enter both OID and Value* | A custom extension needs an OID and a hex value. |

## Related guides

- [Make CRL](MAKE_CRL_DLG_EN.md)
- [Revoke Certificate](REVOKE_CERT_DLG_EN.md)
- [Profile Manager](PROFILE_MAN_DLG_EN.md)
