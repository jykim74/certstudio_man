---
title: "Create an X.509 Certificate Profile"
description: "Create reusable X.509 certificate profiles in CertStudio. Set validity, key usage, SAN, basic constraints, CRLDP and other extensions with examples."
---

# Make Certificate Profile

A **certificate profile** is a template. It stores the validity period, hash and extensions, so you do not have to enter them each time you issue a certificate. Create one profile for each purpose, such as a CA, a web server or a user.

Open it from **Tools > Make Cert Profile** (`Shift+F6`).

![Make cert profile dialog showing the Base tab](../images/make_cert_profile_dlg.png)

## Sample profiles

A new database includes these profiles. You can use them as they are for testing, or copy and change them.

| Profile | Purpose | Validity |
|---|---|---|
| `ROOT_CA` | Self-signed root CA | 3650 days |
| `SSL_CA` | CA below the root CA | 3000 days |
| `SSL_Server` | TLS/SSL server | 365 days |
| `TSP Server` | Time-stamp server | 365 days |
| `OCSP Server` | OCSP server | 365 days |
| `PDF_Signer` | PDF signing | 365 days |

## Create a profile

1. Enter a **Profile Name**.
2. Keep the **Version** at **V3**. Extensions need V3.
3. Choose the **Signature Hash**.
4. Set the **Validity Period**.
5. Keep **Use CSR DN** turned on to take the subject name from the CSR.
6. Open the **Extend1** to **Extend4** tabs and turn on the extensions you need.
7. Click **OK**.

## Base tab

| Field | Description |
|---|---|
| **Profile Name** | Name of the profile. Required. |
| **Version** | X.509 version. Use **V3**. |
| **Signature Hash** | Hash used to sign the certificate. |
| **For CSR Extensions** | Make a profile that adds extensions to a CSR instead of a certificate. |
| **Use Days** | Set the validity as a number of days, months or years from the time of issue. |
| **NotBefore / NotAfter** | Fixed start and end dates. Available when **Use Days** is off. |
| **Use CSR DN** | Take the subject DN from the CSR. |
| **Subject DN Template** | A fixed subject DN. Available when **Use CSR DN** is off. Click **Make DN** for help. |
| **Extension Usage** | Choose which extensions go into the certificate. See below. |
| **Extensions** | Add your own extension by OID and hex value. |

### Extension Usage

| Choice | Result |
|---|---|
| **The Certificate Extensions Only** | Use the extensions in this profile. This is the safest choice. |
| **The CSR Extensions Only** | Use the extensions in the CSR. |
| **Both (certificate takes precedence)** | Use both. If the same extension is in both, use the one from the profile. |
| **Both (CSR takes precedence)** | Use both. If the same extension is in both, use the one from the CSR. |

## Extension tabs

Turn on the check box in a group title to use that extension. For lists, enter a value and click **Add**. To delete one value, right-click it and choose **Delete**. **Clear** deletes all values in the list.

**Critical** means that software must reject the certificate if it does not understand the extension.

| Tab | Extension | What it is for |
|---|---|---|
| **Extend1** | Key Usage | What the key may do, such as sign data or sign certificates. |
| | Policy | Certificate policy OID, the address of the policy document (CPS) and a notice. |
| | Subject Key Identifier | ID of this certificate's key. CertStudio fills it in. |
| | Authority Key Identifier | ID of the CA's key. CertStudio fills it in. |
| **Extend2** | Extended Key Usage | The purpose, such as `serverAuth` or `codeSigning`. |
| | CRLDP | Address where the CRL can be downloaded. |
| | Authority Info Access | Address of the OCSP server or the CA certificate. |
| **Extend3** | Basic Constraints | Whether this is a CA certificate. **Path Len** limits how many CAs can be below it. |
| | Subject Alternative Name | DNS names, email addresses or URIs of the owner. |
| | Issuer Alternative Name | Other names of the CA. |
| **Extend4** | Policy Constraints | Rules for policy checks in the certificate path. |
| | Policy Mappings | Match a policy of one CA with a policy of another. |
| | Name Constraints | Names that a CA may or may not issue certificates for. |

## Recommended extensions

| Certificate | Basic Constraints | Key Usage | Extended Key Usage |
|---|---|---|---|
| Root CA | CA (critical) | `keyCertSign`, `cRLSign` | — |
| Sub CA | CA, Path Len `0` (critical) | `keyCertSign`, `cRLSign`, `digitalSignature` | — |
| TLS server | End Entity | `digitalSignature`, `keyEncipherment` | `serverAuth` |
| TLS client | End Entity | `digitalSignature` | `clientAuth` |
| OCSP server | End Entity | `digitalSignature` | `OCSPSigning` |
| TSP server | End Entity | `digitalSignature`, `nonRepudiation` | `timeStamping` (critical) |

For a TLS server, also add every DNS name to the **Subject Alternative Name**. Web browsers need it.

## Edit or copy a profile

Select **Certificate Profile** in the tree and right-click a profile. You can **View**, **Edit**, **Copy** or **Delete** it. A copy gets the name `<name>_Copy`.

!!! note
    Changing a profile does not change certificates that you already issued.

## Common problems

| Message or symptom | What to do |
|---|---|
| *Please enter a subject DN* | Turn on **Use CSR DN** or enter a DN template. |
| *... has already been added* | The value is already in the list. |
| An extension is missing in the certificate | Check that the group check box is on, that you clicked **Add**, and that **Extension Usage** includes the profile. |

## Related guides

- [Make Certificate](MAKE_CERT_DLG_EN.md)
- [Profile Manager](PROFILE_MAN_DLG_EN.md)
- [Make CRL Profile](MAKE_CRL_PROFILE_DLG_EN.md)
