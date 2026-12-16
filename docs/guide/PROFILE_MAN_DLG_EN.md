---
title: "Profile Manager: Certificate and CRL Profiles"
description: "Use the CertStudio Profile Manager to find, view, select and delete certificate profiles, CSR profiles and CRL profiles in one window."
---

# Profile Manager

Profiles are templates for certificates, CSRs and CRLs. The Profile Manager shows all of them in one window. Other dialogs also open this window when you click **Select** to choose a profile.

Open it from **Tools > Profile Manager**.

![Profile Manager dialog listing certificate profiles and validity periods](../images/profile_man_dlg.png)

## View or delete a profile

1. Click the **Certificate Profile** or **CRL Profile** tab.
2. Select a profile.
3. Click **View** to see its settings, or **Delete** to remove it.

You can also double-click a row to view it, or right-click it for the same commands.

## Certificate Profile tab

Use the drop-down list to choose the type of profile:

- **Certificate**: profiles used to issue certificates.
- **CSR**: profiles that add extensions to a CSR.

| Column | Description |
|---|---|
| **Num** | Profile number. |
| **NotBefore** | Start of the validity period. **CreationTime** means the time when you issue the certificate. |
| **NotAfter** | End of the validity period, such as `365 Days`. |
| **Name** | Profile name. |

## CRL Profile tab

| Column | Description |
|---|---|
| **Num** | Profile number. |
| **ThisUpdate** | Start of the CRL period. **CreationTime** means the time when you make the CRL. |
| **NextUpdate** | End of the CRL period. |
| **Name** | Profile name. |

## Create, edit or copy a profile

The Profile Manager does not create or edit profiles. Use these instead:

- To create: **Tools > Make Cert Profile** or **Tools > Make CRL Profile**.
- To edit or copy: select **Certificate Profile** or **CRL Profile** in the tree of the main window, then right-click a profile.

## Select a profile for another dialog

When you click **Select** in a dialog such as [Make Certificate](MAKE_CERT_DLG_EN.md), this window opens with only the profiles you can use there. Double-click a profile, or select it and click **OK**.

## Good to know

- Deleting a profile does not change certificates or CRLs that you already issued.
- If a service uses the profile, choose another profile in that service before you delete it.
- A CSR profile is not shown when you issue a certificate, and a certificate profile is not shown when you make a CSR.

## Common problems

| Message or symptom | What to do |
|---|---|
| *There are no selected items* | Select a profile first. |
| Your CSR profile is missing | Change the drop-down list to **CSR**. |

## Related guides

- [Make Certificate Profile](MAKE_CERT_PROFILE_DLG_EN.md)
- [Make CRL Profile](MAKE_CRL_PROFILE_DLG_EN.md)
- [CA Manager](CA_MAN_DLG_EN.md)
