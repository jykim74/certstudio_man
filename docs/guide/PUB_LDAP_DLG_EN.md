---
title: "Publish Certificates and CRLs to LDAP"
description: "Publish X.509 certificates and CRLs from CertStudio to an LDAP directory. Set the bind DN, attribute and publish DN, and fix common LDAP errors."
---

# Publish to LDAP

An LDAP directory is a server where programs look up certificates and CRLs. Use this dialog to send a certificate or CRL from CertStudio to your LDAP server, so that others can download it.

This feature needs a Pro license.

![Publish to LDAP dialog with host, bind DN, attribute and publish DN](../images/pub_ldap_dlg.png)

## Before you start

- You need the address of the LDAP server and an account that can add entries.
- The top entry of the directory, such as `C=kr`, should already exist on the server.

## Publish a certificate or CRL

1. Select a certificate or CRL in the list of the main window.
2. Choose **Data > Publish to LDAP** (`Ctrl+Alt+L`). You can also right-click it and choose **Publish Certificate** or **Publish CRL**.
3. Enter the **Host** and **Port**.
4. Enter the **Bind DN** and **Password** of the LDAP account.
5. Choose the **Attribute**.
6. Check the **Publish DN**.
7. Click **OK**.

If the parent entries of the **Publish DN** do not exist, CertStudio creates them.

## Fields

| Field | Description |
|---|---|
| **Host** | LDAP server name or IP address. The default is `localhost`. |
| **Port** | LDAP port. The default is `389`. |
| **Bind DN** | LDAP login name, such as `CN=Manager,C=kr`. |
| **Password** | Password of the LDAP account. |
| **Source information** | The certificate or CRL to publish. |
| **Data Type** | **Certificate** or **CRL**. CertStudio sets this for you. |
| **Attribute** | Where the data is stored in the entry. See below. |
| **Publish DN** | The LDAP entry that receives the data. |
| **Set to default** | Remember the host, port and bind DN. The password is not saved. |

## Choose the attribute

| You publish | Attribute |
|---|---|
| A CA certificate | `caCertificate` |
| A user or server certificate | `userCertificate` |
| A signing certificate, if your directory uses this attribute | `signCertificate` |
| A CRL | `certificateRevocationList` |
| A CRL for CA certificates | `authorityRevocationList` |

!!! note
    **caCertificate** is selected first for every certificate. Change it to `userCertificate` for user and server certificates.

## Choose the Publish DN

- For a certificate, CertStudio fills in the subject DN.
- For a CRL, it uses the LDAP address in the CRL, if there is one.

The address must match the one written in your certificates. For example, if the CRLDP in the certificate is `ldap://localhost:389/CN=CA,C=kr`, publish the CRL to `CN=CA,C=kr`.

## Check the result

Open [Get Data from URI](GET_URI_DLG_EN.md) and download the data from the same address. If that works, other programs can read it too.

## Common problems

| Message | What to do |
|---|---|
| *This is available only in the certificate or CRL list* | Open a certificate or CRL list and select a row. |
| *LDAP bind failed* | Check the host, port, bind DN and password. |
| *failed to create all parent entries* | The top entry may be missing, or the account may not have permission to add entries. |
| *LDAP Publish failed* | Check that the account can write and that the server supports the attribute. |

## Related guides

- [Make CRL](MAKE_CRL_DLG_EN.md)
- [Export Data](EXPORT_DLG_EN.md)
