---
title: "Download a Certificate or CRL from HTTP or LDAP"
description: "Download X.509 certificates and CRLs from HTTP, HTTPS and LDAP addresses and import them into CertStudio. Includes URL examples and error fixes."
---

# Get Data from URI

CAs often publish their certificates and CRLs on a web server or an LDAP server. Use this dialog to download one and save it in your database in one step.

Open it from **Data > Get data from URI** (`Ctrl+Alt+U`).

![Get Data from URI dialog with URI address and LDAP search options](../images/get_uri_dlg.png)

## Download from a web address

1. Enter the address in **URI Address**, for example `http://i.pki.goog/we2.crt`.
2. Click **Get**.

CertStudio finds out whether the data is a certificate or a CRL, and saves it under **Imported Certificate** or **Imported CRL**.

!!! tip "Where do I find the address?"
    Open a certificate in [Certificate Information](CERT_INFO_DLG_EN.md). The `crlDistributionPoints` field has the CRL address, and `authorityInfoAccess` has the CA certificate address. You can paste a value that starts with `URI=` or `URL=`. CertStudio removes that part.

## Download from LDAP

### With an LDAP address

Enter the full address and click **Get**:

```text
ldap://ldap.example.com:389/CN=CA,C=KR?certificateRevocationList
```

If the address has no attribute or filter, CertStudio uses **Type** and **Filter** from the dialog.

### With host and DN

1. Turn on **Use LDAP Host**.
2. Enter the **Host**, **Port** and **DN**.
3. Choose the **Type** of data to get.
4. Click **Get**.

## Fields and buttons

| Item | Description |
|---|---|
| **URI Address** | Address that starts with `http://`, `https://` or `ldap://`. Addresses that worked before are in the list. |
| **Clear URI History** | Delete the saved addresses. |
| **Use LDAP Host** | Enter the LDAP server and DN separately. |
| **Host** | LDAP server name or IP address. The default is `127.0.0.1`. |
| **Port** | LDAP port. The default is `389`. |
| **DN** | The LDAP entry that contains the data. |
| **Scope** | **BASE** reads only the entry of the DN. |
| **Type** | LDAP attribute to read. See below. |
| **Filter** | LDAP search filter. `(objectclass=*)` matches every entry. |

### LDAP types

| Type | Contains |
|---|---|
| `caCertificate` | CA certificate |
| `signCertificate` | Signing certificate |
| `userCertificate` | User or server certificate |
| `certificateRevocationList` | CRL |
| `authorityRevocationList` | CRL for CA certificates |

## Good to know

- CertStudio connects to LDAP without a login. The server must allow anonymous reading.
- A downloaded certificate is not trusted automatically. Check its **FingerPrint** against a value from a source you trust.

## Common problems

| Message | What to do |
|---|---|
| *Failed to retrieve URL* | Check the address and your internet connection. The file must be one certificate or one CRL. |
| *Failed to connect to LDAP server* | Check the host, port and firewall. |
| *Failed to bind to LDAP server* | The server does not allow anonymous access. |
| *Failed to retrieve data from the LDAP server* | Check the DN and the **Type**. |

## Related guides

- [Import Data](IMPORT_DLG_EN.md), for files on your computer
- [Publish to LDAP](PUB_LDAP_DLG_EN.md)
