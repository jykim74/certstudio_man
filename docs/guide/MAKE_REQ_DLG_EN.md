---
title: "Create a CSR (Certificate Signing Request)"
description: "Create a PKCS#10 certificate signing request (CSR) in CertStudio. Enter the subject DN, choose or generate a key, and add extensions step by step."
---

# Make Request (CSR)

A **certificate signing request (CSR)** is a message that asks a CA for a certificate. It contains your name (the subject DN) and your public key, and it is signed with your private key. Use this dialog to create a CSR and save it in your database.

Open it from **Tools > Make Request** (`Shift+F2`), or right-click an unused key in the **KeyPair** list and choose **Make Request**.

![Make request dialog for creating a CSR in CertStudio](../images/make_req_dlg.png)

## Create a CSR with an existing key

1. On the **Select Key** tab, click **Select** and choose a key pair.
2. CertStudio fills in **Name** and **DN** from the key name. Change them if needed.
3. Click **Make DN** if you want help entering the DN.
4. Check the **Signature Hash**. `SHA256` is a good choice for RSA and ECDSA.
5. Click **OK**.

The CSR appears in the **CSR** list and the key is marked as used.

!!! note
    Choose the key first. Selecting a key replaces the text in **Name** and **DN**.

## Create a new key at the same time

1. Enter the **Name** and **DN**.
2. Turn on **Generate Key Pair**. The **Generate Key** tab opens.
3. Enter a key name, then choose the mechanism and key length. These are the same options as in [New Key Pair](NEW_KEY_DLG_EN.md).
4. Click **OK**. CertStudio creates the key and then the CSR.

## Fields

| Field | Description |
|---|---|
| **Name** | Name of the CSR in the database. Required. |
| **DN** | Subject distinguished name: who the certificate is for. Required. |
| **Make DN** | Open a form where you enter each part of the DN. |
| **Challenge Password** | Optional text that some CAs ask for. |
| **UnstructuredName** | Optional extra name. Leave it empty unless your CA asks for it. |
| **Key Name** | The selected key pair, its number and its algorithm. |
| **Generate Key Pair** | Create a new key instead of using an existing one. |
| **Use Extension** | Add extensions, such as alternative names, from a CSR profile. |
| **CSR Profile** | The profile that supplies the extensions. |
| **Signature Hash** | Hash used to sign the CSR. Not used for EdDSA, ML DSA and SLH DSA. |

## How to write a DN

A DN is a list of `name=value` pairs separated by commas:

```text
CN=www.example.com,OU=IT,O=Example Company,C=KR
```

| Part | Meaning | Example |
|---|---|---|
| `CN` | Common name | `www.example.com` |
| `OU` | Department | `IT` |
| `O` | Organization | `Example Company` |
| `L` | City | `Seoul` |
| `ST` | State or province | `Gyeonggi` |
| `C` | Two-letter country code | `KR` |

If every DN ends in the same way, enter that ending as **BaseDN** in [Settings](SETTINGS_DLG_EN.md) (Pro). CertStudio adds it when you select a key.

## Add extensions to the CSR

1. Create a [certificate profile](MAKE_CERT_PROFILE_DLG_EN.md) with **For CSR Extensions** turned on.
2. In this dialog, turn on **Use Extension**.
3. Click **Select** and choose the CSR profile. Click **View** to check it.

!!! tip "Creating a certificate for a website?"
    Web browsers check the **Subject Alternative Name (SAN)**, not the CN. Put the DNS names in the SAN of the CSR profile or the certificate profile.

## Common problems

| Message | What to do |
|---|---|
| *Please enter a DN* | Fill in **DN**, for example `CN=test`. |
| *Please select a keypair* | Click **Select**, or turn on **Generate Key Pair**. |
| *Please select a profile* | Choose a CSR profile, or turn off **Use Extension**. |
| *Failed to create CSR* | Check the DN format. For an HSM key, check that the HSM is connected. |

## Next step

- To sign the CSR with your own CA, see [Make Certificate](MAKE_CERT_DLG_EN.md).
- To send it to another CA, right-click the CSR and choose **Export Request**. See [Export Data](EXPORT_DLG_EN.md).
