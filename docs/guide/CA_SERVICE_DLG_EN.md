---
title: "Run a CMP and SCEP Certificate Server"
description: "Run a CA server with CertStudio that issues certificates over CMP and SCEP. Set the port, profile, CA and TLS, and connect your client."
---

# CA Service

The CA Service issues certificates over the network. Devices and programs send a request, and CertStudio signs it with your CA and sends the certificate back. It supports two protocols on the same port:

- **CMP** (Certificate Management Protocol): issue, update and revoke certificates.
- **SCEP** (Simple Certificate Enrollment Protocol): often used by routers and mobile devices.

This feature needs a Pro license. Open it from **Service > CA Service**.

![CA Service dialog with port, certificate profile, CA certificate and log](../images/ca_service_dlg.png)

## Before you start

- Have a [CA certificate](MAKE_CERT_DLG_EN.md) with its private key in your database.
- Have a [certificate profile](MAKE_CERT_PROFILE_DLG_EN.md) for the certificates you want to issue.
- For CMP with a reference number, [register the user](USER_DLG_EN.md) and create a **RefNum** and **AuthCode**.

## Start the service

1. Check the **Port**. The default is `7300`.
2. Under **Certificate Profile**, click **Select** and choose a profile.
3. Under **CA Server Certificate and Private Key**, click **Select** and choose the CA.
4. Click **Start**.

The **Start** button turns green and the log shows `Listening to port`. Click **Stop** to end the service.

## Service addresses

| Protocol | Address |
|---|---|
| CMP | `http://<your-computer>:7300/CMP` |
| SCEP | `http://<your-computer>:7300/pkiclient.exe` |

## Options

| Option | Description |
|---|---|
| **Set to default** | Remember these settings for next time. |
| **Port** | Network port of the service. |
| **Profile** | Every certificate from this service uses this profile. Click **View** to check it. |
| **Name** (CA) | The CA that signs the certificates. |
| **PIN** | HSM PIN. Used only when the key is in an HSM. |
| **TLS Certificate and Private Key** | Use `https://` with the selected certificate. |
| **Log Clear** | Empty the log in this window. |

## Connect a CMP client

A CMP client can prove who it is in two ways:

| Way | What to enter in the client |
|---|---|
| Reference number and secret | The user's **RefNum** as the reference and the **AuthCode** as the secret. |
| Certificate | A certificate and key that this CertStudio database already knows. |

Example with OpenSSL 3, using a reference number:

```bash
openssl cmp -cmd ir -server http://localhost:7300/CMP \
  -ref 102 -secret pass:2DD08AA6 \
  -newkey new.key -subject "/CN=device01" \
  -certout device01.crt
```

Replace the values for `-ref` and `-secret` with those of your user. `new.key` is a private key file on the client.

## Connect a SCEP client

1. Enter the SCEP address in the client.
2. The client downloads the CA certificate. Compare its fingerprint with the one in CertStudio.
3. The client sends a CSR and receives the certificate.

The service supports `GetCACaps`, `GetCACert` and `PKIOperation`.

!!! warning "Use a trusted network"
    The service accepts connections from every network your computer is on, and it signs certificates automatically. Run it only on a test or protected network, use a firewall and stop it when you do not need it.

## Common problems

| Message | What to do |
|---|---|
| *Select a profile* | Choose a certificate profile. |
| *failed to get CA certificate* | Choose the CA certificate. |
| *failed to start server* | Another program uses the port. Choose another port. |
| *There is no reference number* (log) | No user has this **RefNum**. Check the user list. |
| *There is no certificate(KID: ...)* (log) | The client used a certificate that is not in this database. |
| *There is no DN value.* (log) | Set the subject name in the client. |

## Related guides

- [Register User](USER_DLG_EN.md)
- [ACME Service](ACME_SERVICE_DLG_EN.md), for ACME and EST
- [OCSP Service](OCSP_SERVICE_DLG_EN.md)
