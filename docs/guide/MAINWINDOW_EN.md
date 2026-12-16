---
title: "CertStudio Main Window: Menus, Toolbar and Shortcuts"
description: "Learn the CertStudio main window. Find every menu, toolbar button and keyboard shortcut, and follow a simple workflow to issue your first certificate."
---

# CertStudio Main Window

The main window is where you work with all your PKI data: key pairs, certificate requests (CSRs), certificates, CRLs and profiles. This page explains each area of the window and lists every menu command.

![CertStudio main window with the PKI tree, certificate list and details panel](../images/mainwindow.png)

## Parts of the window

| Area | What it does |
|---|---|
| **Title bar** | Shows the edition (**Pro** or **Lite**) and the open database. |
| **Menu and toolbar** | Start a task, such as creating a key or issuing a certificate. |
| **Tree** (left) | Choose the type of data to show. Each CA has its own **Certificate**, **CRL** and **Revoked List** items. |
| **List** (top right) | Shows the records of the selected tree item. |
| **Page and search bar** (middle right) | Move between pages or search the list. |
| **Information** tab (bottom right) | Shows the details of the selected record. |
| **Log** tab (bottom right) | Shows messages from CertStudio. Available in Pro when the log tab is turned on. |

## What each tree item contains

| Tree item | Contents |
|---|---|
| **KeyPair** | Public and private key pairs. |
| **CSR** | Certificate signing requests. |
| **User** | Registered users. |
| **Certificate Profile** | Templates for certificates and CSR extensions. |
| **CRL Profile** | Templates for CRLs. |
| **RootCA** | Your root CAs. Open a CA to see what it issued and the CAs below it (**SubCA**). |
| **Imported Certificate** | Certificates brought in from a file or a URI. |
| **Imported CRL** | CRLs brought in from a file or a URI. |

## Issue your first certificate

A new database already contains sample profiles such as `ROOT_CA`, `SSL_CA` and `SSL_Server`, so you can start right away.

1. Create a database with **File > New**.
2. [Create a key pair](NEW_KEY_DLG_EN.md) for the root CA.
3. [Create a CSR](MAKE_REQ_DLG_EN.md) with that key.
4. [Issue the root CA certificate](MAKE_CERT_DLG_EN.md). Select the `ROOT_CA` profile and turn on **SelfSign**.
5. Create a second key pair and CSR for your server.
6. Issue the server certificate. Select the `SSL_Server` profile and your CA as the issuer.
7. [Export the certificate](EXPORT_DLG_EN.md) to a file.

!!! tip
    The sample profiles contain test addresses such as `localhost`. Check them in the [Profile Manager](PROFILE_MAN_DLG_EN.md) before you issue certificates for real use.

## Work with the list

- **Click** a row to see its details in the **Information** tab.
- **Double-click** a key pair, CSR, certificate, CRL, profile or revoked item to open its viewer.
- **Right-click** a row to see the commands for that item, such as export, view, delete, revoke or renew.
- **Right-click** a tree item to create or import that type of data.

### Search and move between pages

1. Choose what to search in the drop-down list. The choices depend on the list. For certificates they are **Page**, **SubjectDN** and **Serial**.
2. Type the value.
3. Click **Search**.

Choose **Page** and type a number to jump to that page. Use `<` and `>` to move one page, and `<<` and `>>` to go to the first or last page. Set the number of rows per page with **ListCount** in [Settings](SETTINGS_DLG_EN.md).

## Menus and shortcuts

### File

| Command | Shortcut | Use it to |
|---|---|---|
| **New** | `Ctrl+N` | Create a new database file. |
| **Open...** | `Ctrl+O` | Open a database file. |
| [**Remote Database**](REMOTE_DB_DLG_EN.md) | `Ctrl+R` | Connect to a database server. |
| **Logout** | `Ctrl+T` | Close the current database. |
| **Recent Files** | — | Open one of the last 10 databases. |
| **Quit** | `Ctrl+Q` | Close CertStudio. |

Only one database can be open at a time. Use **Logout** before you create or open another one.

### View (Pro)

Choose which buttons appear on the toolbar. **Set Default** brings back the original toolbar. Restart CertStudio to see the change.

### Tools

| Command | Shortcut | Use it to |
|---|---|---|
| [**New keypair**](NEW_KEY_DLG_EN.md) | `Shift+F1` | Create a key pair. |
| [**Make Request**](MAKE_REQ_DLG_EN.md) | `Shift+F2` | Create a CSR. |
| [**Register User**](USER_DLG_EN.md) | `Shift+F4` | Register a user. |
| [**Make Cert Profile**](MAKE_CERT_PROFILE_DLG_EN.md) | `Shift+F6` | Create a certificate template. |
| [**Make CRL Profile**](MAKE_CRL_PROFILE_DLG_EN.md) | `Shift+F7` | Create a CRL template. |
| [**Make Certificate**](MAKE_CERT_DLG_EN.md) | `Shift+F8` | Issue a certificate. |
| [**Make CRL**](MAKE_CRL_DLG_EN.md) | `Shift+F9` | Issue a CRL. |
| [**Revoke Certificate**](REVOKE_CERT_DLG_EN.md) | `Shift+F10` | Revoke the selected certificate. |
| [**CA Manager**](CA_MAN_DLG_EN.md) | `Shift+F11` | Browse CA certificates, keys and CSRs. |
| [**Profile Manager**](PROFILE_MAN_DLG_EN.md) | `Shift+F11` | Browse profiles. |

!!! note
    **CA Manager** and **Profile Manager** share the same shortcut. If `Shift+F11` does not open the one you want, use the menu or the toolbar.

### Data

| Command | Shortcut | Use it to |
|---|---|---|
| [**Import data**](IMPORT_DLG_EN.md) | `Ctrl+Alt+I` | Import keys, CSRs, certificates, CRLs or PFX files. |
| [**Get data from URI**](GET_URI_DLG_EN.md) | `Ctrl+Alt+U` | Download a certificate or CRL. |
| [**Publish to LDAP**](PUB_LDAP_DLG_EN.md) (Pro) | `Ctrl+Alt+L` | Send a certificate or CRL to an LDAP server. |
| [**Set Passwd**](SET_PASS_DLG_EN.md) (Pro) | `Ctrl+Alt+P` | Encrypt the stored private keys. |
| [**Change Passwd**](SET_PASS_DLG_EN.md#change-the-password) (Pro) | `Ctrl+Alt+C` | Change the private key password. |

### Service (Pro)

| Command | Shortcut | Use it to |
|---|---|---|
| [**TSP Service**](TSP_SERVICE_DLG_EN.md) | `Shift+T` | Run a time-stamp server. |
| [**OCSP Service**](OCSP_SERVICE_DLG_EN.md) | `Shift+O` | Run a certificate status server. |
| [**CA Service**](CA_SERVICE_DLG_EN.md) | `Shift+C` | Run a CMP and SCEP server. |
| [**ACME Service**](ACME_SERVICE_DLG_EN.md) | `Shift+A` | Run an ACME and EST server. |

### Help

| Command | Shortcut | Use it to |
|---|---|---|
| [**Settings**](SETTINGS_DLG_EN.md) | — | Change how CertStudio works. |
| **Clear Log** (Pro) | `F9` | Empty the log. |
| **Log** (Pro) | `F10` | Pause or resume the log. |
| [**License Information**](LCN_INFO_DLG_EN.md) | — | See or add a license. |
| **Manual** | — | Open this manual. |
| **Bug or Issue Report** | — | Report a problem on GitHub. |
| **Q and A** | — | Ask a question on GitHub. |
| **About CertStudio** | `F1` | See the version. |

## Lite and Pro

CertStudio runs as **Lite** without a license and as **Pro** with a valid license.

| Feature | Lite | Pro |
|---|---|---|
| Create, import and export keys | RSA only | All supported algorithms |
| Publish to LDAP | No | Yes |
| Private key password | No | Yes |
| Renew certificates | No | Yes |
| TSP, OCSP, CA and ACME services | No | Yes |
| PKCS#11 (HSM) | No | Yes |
| Log tab and toolbar customization | No | Yes |

## Common problems

| Message | What to do |
|---|---|
| *The database is not connected.* | Open or create a database first. |
| *Database is already open* | Choose **File > Logout**, then try again. |
| A menu command is gray | The command needs a Pro license. See [License Information](LCN_INFO_DLG_EN.md). |
