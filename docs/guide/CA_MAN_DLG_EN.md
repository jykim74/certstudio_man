---
title: "CA Manager: Manage CA Certificates, Keys and CSRs"
description: "Use the CertStudio CA Manager to find, view, select and delete CA certificates, key pairs and certificate signing requests in one window."
---

# CA Manager

The CA Manager shows your CA certificates, key pairs and CSRs in one window. You can look for a record, view it or delete it. Other dialogs also open this window when you click **Select**.

Open it from **Tools > CA Manager** (`Shift+F11`).

![CA Manager dialog listing CA certificates with View and Delete buttons](../images/ca_man_dlg.png)

## View or delete a record

1. Click the **CA Certificate**, **Key Pair** or **CSR** tab.
2. Use the drop-down lists to show only the records you need.
3. Select a row.
4. Click **View** to see the details, or **Delete** to remove the record.

You can also double-click a row to view it, or right-click it for the same commands.

!!! note
    The window stays open while you work in the main window. That is why the title shows `[MODALESS]`.

## CA Certificate tab

| Item | Description |
|---|---|
| **Include TSP and OCSP** | Also show server certificates that are marked for TSP, OCSP or TLS services. |
| Algorithm list | Show **Any** algorithm or only one, such as RSA or ECDSA. |
| **Num** | Record number in the database. |
| **Expire** | Date when the certificate expires. |
| **Algorithm** | Signature algorithm. |
| **Subject DN** | Name of the certificate owner. |

## Key Pair tab

| Item | Description |
|---|---|
| Status list | **NotUsed** shows keys without a CSR. **Used** shows keys that already have one. |
| Algorithm list | Show one algorithm only. |
| **RegTime** | Date when the key was added. |
| **Algorithm** | Key algorithm. |
| **Name** | Key name. |

A key stored in an HSM has a different icon.

## CSR tab

| Item | Description |
|---|---|
| Status list | **NotUsed** shows CSRs without a certificate. **Used** shows CSRs that already have one. |
| Algorithm list | Show one algorithm only. |
| **RegTime** | Date when the CSR was added. |
| **Subject DN** | Name in the CSR. |
| **Name** | CSR name. |

## Select a record for another dialog

When you click **Select** in a dialog such as [Make Certificate](MAKE_CERT_DLG_EN.md), the same window opens with only the tab you need. Double-click a row, or select it and click **OK**.

!!! tip "Can't find your key or CSR?"
    The list first shows **NotUsed** records. Change the status list to **Used** to see the others.

## Before you delete

!!! warning
    A deleted record cannot be brought back. If you delete the key pair of a CA, you can no longer issue certificates or CRLs with that CA. Make a backup of your database first.

## Common problems

| Message or symptom | What to do |
|---|---|
| *No items selected* | Select a row first. |
| A TSP, OCSP or TLS certificate is missing | Turn on **Include TSP and OCSP**. If it is still missing, issue it again and answer **Yes** when CertStudio asks if you want to use it for that server. |

## Related guides

- [New Key Pair](NEW_KEY_DLG_EN.md)
- [Make Request](MAKE_REQ_DLG_EN.md)
- [Profile Manager](PROFILE_MAN_DLG_EN.md)
