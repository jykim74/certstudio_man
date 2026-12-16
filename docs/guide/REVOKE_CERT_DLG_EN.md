---
title: "Revoke a Certificate and Choose a Reason"
description: "Revoke an X.509 certificate in CertStudio. Learn when to revoke, what each revocation reason means, and how to share the change by CRL or OCSP."
---

# Revoke Certificate

Revoke a certificate when it must not be trusted any more, even though it has not expired. For example, the private key was stolen, the server was shut down or the person left the company.

Open it from **Tools > Revoke Certificate** (`Shift+F10`), or right-click a certificate and choose **Revoke Certificate**.

![Revoke certificate dialog with subject DN, serial, date and reason](../images/revoke_cert_dlg.png)

## Revoke a certificate

1. In the tree, open the CA and select **Certificate**.
2. Select the certificate in the list.
3. Open **Revoke Certificate**.
4. Check **Subject DN** to make sure it is the right certificate.
5. Set the **DateTime**. The current time is filled in.
6. Choose the **Reason**.
7. Click **OK**.

CertStudio marks the certificate as revoked and opens the **Revoked List** of its CA.

!!! warning
    There is no second question after you click **OK**. Check the certificate carefully first.

## Fields

| Field | Description |
|---|---|
| **Subject DN** | Name of the certificate owner. Read-only. |
| **Serial** | Number of the certificate. Read-only. |
| **DateTime** | When the certificate stopped being trusted. |
| **Reason** | Why it was revoked. |

## Choose a reason

| Reason | Use it when |
|---|---|
| `unspecified` | You do not want to give a reason. |
| `keyCompromise` | The private key was stolen or may be known to others. |
| `CACompromise` | The CA's private key was stolen. |
| `affiliationChanged` | The owner's name or organization changed. |
| `superseded` | A new certificate replaces this one. |
| `cessationOfOperation` | The server or service is no longer used. |
| `certificateHold` | You want to stop trust for a time. |
| `removeFromCRL` | A certificate on hold is trusted again. Used in delta CRLs. |

The list also contains `holdInstruction`, `keyTime` and `CAKeyTime`. Most users do not need them.

## Tell other software about the change

Revoking changes only your database. Other software learns about it in one of these ways:

- **CRL:** [make a new CRL](MAKE_CRL_DLG_EN.md) and publish it. An old CRL does not contain the new revocation.
- **OCSP:** if the [OCSP Service](OCSP_SERVICE_DLG_EN.md) is running, it answers *revoked* right away.

## Check the result

Right-click the certificate and choose **Status Certificate** to see the status, reason and date. To see all revoked certificates, select **Revoked List** under the CA.

## Common problems

| Message | What to do |
|---|---|
| *There is no certificate selected* | Select a certificate in the list first. |
| *Select a certificate* | Open a **Certificate** list. Another type of list is open now. |
| *RootCA cannot be revoked* | A self-signed root CA cannot be revoked. Remove it from the trusted list of each system instead. |
