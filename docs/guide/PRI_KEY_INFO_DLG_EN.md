---
title: "View Private and Public Key Details"
description: "View RSA, ECC, DSA, EdDSA, ML-DSA and SLH-DSA key details in CertStudio. Learn why private values show [hidden] and how to export a key."
---

# View Private Key

This window shows the numbers that make up a key, such as the RSA modulus or the ECC curve. It is useful for checking a key, comparing two keys or learning how keys work.

To open it, select **KeyPair** in the tree and double-click a key. You can also right-click a key and choose **View PrivateKey** or **View PublicKey**.

![View Private Key window showing RSA values with private parts hidden](../images/pri_key_info_dlg.png)

## Why do I see [hidden]?

CertStudio hides the secret values so that nobody can read them over your shoulder. To show them:

1. Open **Help > Settings** and click the **Advanced** tab.
2. Turn on **Show private key value**.
3. Click **OK**, then open the key again.

!!! warning
    Anyone who gets the private values can copy your key. Turn the option off when you are done, and do not share screenshots of this window.

## Information shown

**KID** at the top is the key ID. Two records with the same KID use the same key, so you can use it to find the certificate that belongs to a key.

Only the tab for the key's algorithm is active. The small box next to each value shows its length in bytes. It shows `-1` for a hidden value.

### RSA tab

| Field | Meaning | Secret? |
|---|---|---|
| **PublicExponent (E)** | Public exponent. `010001` is 65537. | No |
| **Modulus (N)** | The main public number. 256 bytes means RSA 2048. | No |
| **PrivateExponent (D)** | Used to sign and decrypt. | Yes |
| **Prime1 (P), Prime2 (Q)** | The two prime numbers behind the key. | Yes |
| **Exponent1, Exponent2, Coefficient** | Values that make signing faster. | Yes |

### ECC tab

Used for ECDSA and SM2 keys.

| Field | Meaning | Secret? |
|---|---|---|
| **Curve OID** | ID and name of the curve. | No |
| **PrivateKey** | Private key value. | Yes |
| **PubX, PubY** | Public key as a point on the curve. | No |

### DSA tab

| Field | Meaning | Secret? |
|---|---|---|
| **Prime (P), Subprime (Q), Generator (G)** | Shared parameters. | No |
| **PublicKey** | Public key value. | No |
| **PrivateKey** | Private key value. | Yes |

### Raw tab

Used for EdDSA, ML-DSA and SLH-DSA keys. The tab name changes to the algorithm name.

| Field | Meaning | Secret? |
|---|---|---|
| **Name, Param** | Algorithm and parameter set. | No |
| **Raw PublicKey** | Public key value. | No |
| **Raw PrivateKey** | Private key value. | Yes |

## Buttons

| Button | What it does |
|---|---|
| **Export** | [Save the key](EXPORT_DLG_EN.md) to a file. |
| **Insert To HSM** | Copy the key to your HSM. Shown only when it can be used with this key. |
| **Close** | Close the window. |

## Common problems

| Message or symptom | What to do |
|---|---|
| *The HSM private key is not available* | Connect the HSM and check the PKCS#11 options in [Settings](SETTINGS_DLG_EN.md). |
| *There is no HSM setting* | Turn on **Use PKCS11** in [Settings](SETTINGS_DLG_EN.md). |

## Related guides

- [New Key Pair](NEW_KEY_DLG_EN.md)
- [Export Data](EXPORT_DLG_EN.md)
- [Private key password](SET_PASS_DLG_EN.md)
