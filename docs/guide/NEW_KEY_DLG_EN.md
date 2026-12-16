---
title: "Generate a Key Pair: RSA, ECDSA, EdDSA, ML-DSA"
description: "Generate RSA, ECDSA, DSA, EdDSA, SM2, ML-DSA and SLH-DSA key pairs in CertStudio. Step-by-step guide with key sizes, curves and HSM options."
---

# New Key Pair

Every certificate starts with a key pair. The **private key** is secret and is used to sign. The **public key** goes into the certificate so that others can check your signatures. Use this dialog to create a key pair and save it in your database.

Open it from **Tools > New keypair** (`Shift+F1`).

![New keypair dialog with mechanism, key length and exponent options](../images/new_key_dlg.png)

## Create a key pair

1. Enter a **Name** that is easy to recognize, such as `Web Server 2026`.
2. Select the algorithm under **Mechanism** or **PQC**.
3. Select the key length, curve or parameter set on the right.
4. For RSA, keep the **Exponent** at `65537` unless you have a special reason to change it.
5. Click **OK**.

The new key appears in the **KeyPair** list.

!!! tip "Which one should I choose?"
    If you are not sure, choose **RSA** with **2048** or **3072**. It works with almost all software. Choose **ECDSA** with `prime256v1` if you want smaller and faster keys.

## Fields

| Field | Description |
|---|---|
| **Name** | Name of the key pair in the database. Required. |
| **Mechanism** | The key algorithm: RSA, ECDSA, DSA, EdDSA or SM2. |
| **PQC** | Post-quantum algorithms, made to resist attacks by quantum computers: ML DSA or SLH DSA. |
| **Exponent** | RSA public exponent. Used for RSA only. |
| **Key Length** | Key size, curve or parameter set. The label and choices change with the algorithm. |
| **To PKCS#11** | Create the key inside a hardware security module (HSM) or token. |
| **Set to default** | Remember the algorithm and key length for next time. |

## Supported algorithms

| Algorithm | Choices | Notes |
|---|---|---|
| **RSA** | 1024, 2048, 3072, 4096, 8192 | Works almost everywhere. 1024 is too weak for real use. |
| **ECDSA** | `prime256v1`, `secp384r1`, `secp521r1`, `secp256k1` and more | Small and fast. `prime256v1` is also called P-256. |
| **DSA** | 1024, 2048, 3072 | For older systems only. |
| **EdDSA** | Ed25519, Ed448 | Modern and fast, but check that your software supports it. |
| **SM2** | SM2 | Chinese national standard. Used with the SM3 hash. |
| **ML DSA** | ML-DSA-44, ML-DSA-65, ML-DSA-87 | Post-quantum. A higher number is stronger. |
| **SLH DSA** | SHA2 or SHAKE, 128 to 256, `s` or `f` | Post-quantum. `s` makes smaller signatures; `f` signs faster. |

The Lite edition supports RSA only.

## Store the key in an HSM

**To PKCS#11** is gray until an HSM is set up.

1. Open **Help > Settings > Advanced**.
2. Turn on **Use PKCS11**, then set the library path, slot index and PIN.
3. Open **New keypair** again and turn on **To PKCS#11**.

SM2, ML DSA and SLH DSA keys cannot be created in an HSM from this dialog.

## Keep your private keys safe

By default, private keys are stored in the database without encryption. In Pro, use [Set Passwd](SET_PASS_DLG_EN.md) to encrypt them. Keep a backup of your database in a safe place, because a lost private key cannot be created again.

## Common problems

| Message or symptom | What to do |
|---|---|
| *Please enter a name* | Fill in **Name**. |
| Only RSA can be selected | You are using Lite. A Pro license is needed for other algorithms. |
| *No PKCS11 settings* | Set up PKCS#11 in [Settings](SETTINGS_DLG_EN.md). |
| *failed to generate key pair* with an HSM | Check the PIN, the slot index and that the token supports the algorithm. |

## Next step

[Create a certificate signing request (CSR)](MAKE_REQ_DLG_EN.md) with your new key. You can also right-click the key in the list and choose **Make Request**.
