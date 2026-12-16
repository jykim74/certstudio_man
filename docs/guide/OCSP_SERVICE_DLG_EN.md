---
title: "Run an OCSP Server (Responder)"
description: "Run an OCSP responder with CertStudio to answer certificate status requests. Set the CA, OCSP certificate and TLS, then test it with OpenSSL."
---

# OCSP Service

**OCSP** (Online Certificate Status Protocol) lets a program ask: "Is this certificate still good?" The OCSP Service looks in your CertStudio database and answers *good*, *revoked* or *unknown*.

This feature needs a Pro license. Open it from **Service > OCSP Service**.

![OCSP Service dialog with port, CA certificate and OCSP server certificate](../images/ocsp_service_dlg.png)

## Before you start

You need a certificate for the OCSP server:

1. Create a key pair and a CSR for the server.
2. [Issue a certificate](MAKE_CERT_DLG_EN.md) with the `OCSP Server` profile. Use the same CA that issued the certificates you want to check.
3. When CertStudio asks *Would you like to use this certificate for the OCSP server?*, choose **Yes**.

## Start the service

1. Check the **Port**. The default is `7100`.
2. Under **CA certificate and private key**, click **Select** and choose the CA.
3. Under **OCSP Server Certificate and Private Key**, click **Select** and choose the OCSP certificate.
4. Click **Start**.

The **Start** button turns green and the log shows `Listening to port`. Click **Stop** to end the service.

The address of the service is:

```text
http://<your-computer>:7100/OCSP
```

## Options

| Option | Description |
|---|---|
| **Set to default** | Remember these settings for next time. |
| **Port** | Network port of the service. |
| **Need Sign** | Accept only signed requests. The signer's certificate must be in your database and must be valid. |
| **CA** | The CA whose certificates are checked. One service works for one CA. |
| **OCSP** | Certificate that signs the answers. |
| **PIN** | HSM PIN. Used only when the key is in an HSM. |
| **TLS Certificate and Private Key** | Use `https://` with the selected certificate. |
| **Log Clear** | Empty the log in this window. |

## Test with OpenSSL

[Export](EXPORT_DLG_EN.md) the CA certificate as `ca.crt` and the certificate to check as `server.crt`, both in PEM format. Then run:

```bash
openssl ocsp -issuer ca.crt -cert server.crt \
  -url http://localhost:7100/OCSP -CAfile ca.crt -resp_text
```

If your CA is below a root CA, put both CA certificates in the file you use for `-CAfile`.

| Answer | Meaning |
|---|---|
| `good` | The certificate is in the database and is not revoked. |
| `revoked` | The certificate was revoked. The time and reason are included. |
| `unknown` | Another CA issued the certificate, or it is not in the database. |

When you [revoke a certificate](REVOKE_CERT_DLG_EN.md), the next answer is already *revoked*. You do not need to make a CRL.

!!! note
    OCSP does not check the expiry date. A certificate that has expired can still get the answer *good*.

## Tell programs where the OCSP server is

Programs find the server by reading the certificate. In the [certificate profile](MAKE_CERT_PROFILE_DLG_EN.md), open **Extend2**, turn on **Authority Info Access**, choose **OCSP** and add the address. Do this before you issue certificates, because an issued certificate cannot be changed.

## Use HTTPS

Turn on **TLS Certificate and Private Key** and select a TLS server certificate. The key must be RSA, ECDSA or DSA and cannot be in an HSM. Most OCSP servers use plain `http://`, because the answers are already signed.

!!! warning
    The service accepts connections from every network your computer is on. Use a firewall if only some computers should reach it.

## Common problems

| Message | What to do |
|---|---|
| *failed to get CA certificate* | Select the CA. |
| *failed to get OCSP certificate* | Select the OCSP server certificate. |
| *failed to start server* | Another program uses the port. Choose another port. |
| *KeyHash is mismatched* (log) | The certificate belongs to another CA. Select that CA in the service. |
| *Request must be signed* (log) | Sign the request or turn off **Need Sign**. |

## Related guides

- [Revoke Certificate](REVOKE_CERT_DLG_EN.md)
- [Make CRL](MAKE_CRL_DLG_EN.md)
- [TSP Service](TSP_SERVICE_DLG_EN.md)
