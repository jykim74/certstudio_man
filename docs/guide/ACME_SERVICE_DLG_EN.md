---
title: "Run a Local ACME and EST Server"
description: "Run a local ACME server with CertStudio. Set up HTTP-01, DNS-01 and TLS-ALPN-01 challenges, EST login and TLS for automatic certificates."
---

# ACME Service

**ACME** is the protocol that tools such as Certbot use to get certificates automatically. With the ACME Service you can run your own ACME server for testing. The same service also supports **EST** (Enrollment over Secure Transport).

This feature needs a Pro license. Open it from **Service > ACME Service**.

![ACME Service dialog with profile, CA, challenge settings and TLS](../images/acme_service_dlg.png)

## Before you start

- Have a [CA certificate](MAKE_CERT_DLG_EN.md) with its private key in your database.
- Have a [certificate profile](MAKE_CERT_PROFILE_DLG_EN.md) for TLS servers, such as `SSL_Server`.
- Have a TLS server certificate for the service. Most ACME clients need `https://`. Its **Subject Alternative Name** must contain `localhost`, as in the sample `SSL_Server` profile. Answer **Yes** when CertStudio asks about the TLS server.

## Start the service

1. Check the **Port**. The default is `7800`.
2. Under **Certificate Profile**, click **Select** and choose a profile.
3. Under **CA Certificate and Private Key**, click **Select** and choose the CA.
4. On the **ACME** tab, choose the challenges to support.
5. Turn on **TLS Certificate and Private Key** and select the TLS server certificate.
6. Click **Start**.

The **Start** button turns green and the log shows `TLS Listening to port`. Click **Stop** to end the service.

## Service addresses

| Protocol | Address |
|---|---|
| ACME directory | `https://localhost:7800/ACME/directory` |
| EST | `https://<your-computer>:7800/EST/cacerts` |

Write `ACME` and `EST` in capital letters. EST also supports `simpleenroll`, `simplereenroll` and `csrattrs`.

!!! note "Run the ACME client on the same computer"
    The ACME server gives clients links that start with `https://localhost`. A client on another computer cannot follow them. EST does not have this limit.

## General options

| Option | Description |
|---|---|
| **Set to default** | Remember the settings for next time. The EST login is not saved. |
| **Port** | Network port of the service. |
| **Always treat challenges as valid** | Skip the domain check. See the warning below. |
| **PIN** | HSM PIN. Used only when the key is in an HSM. |
| **Log Clear** | Empty the log in this window. |

!!! warning "Always treat challenges as valid"
    This option is on when you first open the dialog. Anyone who can reach the service can then get a certificate for **any** name. It is useful for a quick test. Turn it off when you want the server to check who owns the domain.

## ACME tab: challenges

A challenge is how the server checks that the client controls the domain name.

| Challenge | How the server checks | Port |
|---|---|---|
| **HTTP01** | Reads a file from the client's web server. | 80 |
| **DNS01** | Reads a TXT record from DNS. | 53 |
| **TLS ALPN01** | Opens a special TLS connection to the client. | 443 |

Turn on the challenges you want to offer.

**Fixed Server** is for test networks without real DNS. The server then always connects to the **Host** and **Port** you enter instead of looking up the domain name.

## EST tab: login

Turn on **EST Server requires authorization** and enter a **UserID** and **Passwd**. EST clients must then log in (HTTP Basic). Use it together with TLS, so that the password is not sent as plain text.

## Test with Certbot

[Export](EXPORT_DLG_EN.md) your root CA certificate as a PEM file, for example `root.crt`. Then run Certbot on the same computer:

```bash
REQUESTS_CA_BUNDLE=root.crt certbot certonly --standalone \
  --server https://localhost:7800/ACME/directory \
  -d www.example.com
```

`REQUESTS_CA_BUNDLE` tells Certbot to trust your CA. Turn on **Support HTTP01 Challenge** for this example.

## Common problems

| Message or symptom | What to do |
|---|---|
| *Select a profile* | Choose a certificate profile. |
| *failed to get CA certificate* | Choose the CA certificate. |
| *failed to start server* | Another program uses the port. Choose another port. |
| *TLS does not support PKCS11* | Choose a TLS certificate whose key is not in an HSM. |
| The client reports a certificate error | Add your root CA to the client's trusted certificates. Check that the TLS certificate contains `localhost`. |
| *check fail* (log) | The server could not reach the client. Check DNS, the firewall and the challenge port. |
| The address is not found | Use capital letters for `/ACME/` and `/EST/`. |

!!! note
    The TLS key must be RSA, ECDSA or DSA. The service accepts connections from every network your computer is on, so use a firewall.

## Related guides

- [CA Service](CA_SERVICE_DLG_EN.md), for CMP and SCEP
- [Make Certificate Profile](MAKE_CERT_PROFILE_DLG_EN.md)
