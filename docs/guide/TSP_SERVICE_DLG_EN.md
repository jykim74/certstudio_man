---
title: "Run a Time-Stamp (TSP) Server, RFC 3161"
description: "Run a time-stamp protocol (TSP) server with CertStudio. Set the port, TSP certificate, login and TLS, then send a test request with OpenSSL."
---

# TSP Service

A **time-stamp** proves that a file existed at a certain time. The TSP Service receives time-stamp requests, signs the current time and sends back the answer. Use it to test document signing and code signing programs.

This feature needs a Pro license. Open it from **Service > TSP Service**.

![TSP Service dialog with port, TSP certificate, authorization and TLS](../images/tsp_service_dlg.png)

## Before you start

You need a certificate for the time-stamp server:

1. Create a key pair and a CSR for the server.
2. [Issue a certificate](MAKE_CERT_DLG_EN.md) with the `TSP Server` profile.
3. When CertStudio asks *Would you like to use this certificate for the TSP server?*, choose **Yes**.

## Start the service

1. Check the **Port**. The default is `7200`.
2. Under **TSP Server Certificate and Private Key**, click **Select** and choose the certificate.
3. Click **Start**.

The **Start** button turns green and the log shows `Listening to port`. Click **Stop** to end the service.

The address of the service is:

```text
http://<your-computer>:7200/TSP
```

## Options

| Option | Description |
|---|---|
| **Set to default** | Remember the port, certificates and TLS choice for next time. |
| **Port** | Network port of the service. |
| **Need Nonce** | Reject requests without a nonce. A nonce is a random number that stops old answers from being used again. |
| **PKCS#7** | Make the answer in PKCS#7 format. Turn it off to use CMS format. |
| **TSP** | Certificate that signs the time-stamps. Click **View** to check it. |
| **PIN** | HSM PIN. Used only when the key is in an HSM. |
| **Authorization** | Ask clients for a **UserID** and **Passwd** (HTTP Basic). |
| **TLS Server Certificate and Private Key** | Use `https://` with the selected certificate. |
| **Log Clear** | Empty the log in this window. |

!!! note
    The user ID, password, **Need Nonce** and **PKCS#7** are not remembered by **Set to default**. Check them each time you start the service.

## Test with OpenSSL

1. Make a request:

    ```bash
    openssl ts -query -data file.txt -sha256 -cert -out request.tsq
    ```

2. Send it to the service:

    ```bash
    curl -H "Content-Type: application/timestamp-query" \
      --data-binary @request.tsq \
      http://localhost:7200/TSP -o response.tsr
    ```

3. Look at the answer:

    ```bash
    openssl ts -reply -in response.tsr -text
    ```

If you turned on **Authorization**, add `-u userid:password` to the `curl` command.

## Use HTTPS

1. Issue a certificate with the `SSL_Server` profile and answer **Yes** when asked about the TLS server.
2. Turn on **TLS Server Certificate and Private Key** and select the certificate.
3. Start the service and use `https://` in the address.

The TLS key must be RSA, ECDSA or DSA and cannot be in an HSM.

!!! warning
    The service accepts connections from every network your computer is on. Use a firewall if only some computers should reach it. The time comes from your computer's clock, so make sure the clock is correct.

## Common problems

| Message | What to do |
|---|---|
| *failed to get TSP certificate* | Select a certificate first. |
| *failed to start server* | Another program uses the port. Choose another port. |
| *The server has already started.* | Click **Stop** before you start it again. |
| *Nonce value is required* (log) | The client did not send a nonce. Change the client or turn off **Need Nonce**. |
| *Authorization fail* (log) | The client sent the wrong user ID or password. |
| *Invalid URL* (log) | The address must end with `/TSP`. |

## Related guides

- [OCSP Service](OCSP_SERVICE_DLG_EN.md)
- [Make Certificate Profile](MAKE_CERT_PROFILE_DLG_EN.md)
