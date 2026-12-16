---
title: "Connect CertStudio to a Remote Database (MySQL, PostgreSQL)"
description: "Connect CertStudio to a MySQL, MariaDB, PostgreSQL or ODBC database. Learn each field, the default ports and how to fix connection errors."
---

# Remote Database

CertStudio normally keeps your PKI data in a local file. With **Remote Database** you can keep it on a database server instead, for example to use the same data from more than one computer.

Open it from **File > Remote Database** (`Ctrl+R`).

![Remote Database dialog with database type, hostname and login fields](../images/remote_db_dlg.png)

## Before you start

- Close the current database with **File > Logout**. Only one database can be open at a time.
- Ask your database administrator for the hostname, database name, username and password.
- Make sure the CertStudio tables already exist in the database. This dialog connects to a database; it does not create one.

## Connect to the server

1. Select the **Database Type**.
2. Enter the **Hostname**.
3. Enter the **Database Name**, **Username** and **Password**.
4. Click **Connect**.
5. If the private keys are protected with a password, enter that password too.

When the connection works, the dialog closes, the tree is filled and the title bar shows `RemoteDB`.

## Fields and buttons

| Item | Description |
|---|---|
| **Database Type** | **MySQL/MariaDB**, **PostgreSQL** or **Open DB Connectivity (ODBC)**. |
| **Hostname** | Name or IP address of the server. The default is `localhost`. |
| **Database Name** | Name of the database on the server. The default is `certstudio`. |
| **Username** | Database account name. |
| **Password** | Password of the database account. |
| **Clear** | Empty all text fields. |
| **Connect** | Connect to the server. |
| **Close** | Close the dialog without connecting. |

All text fields are required.

## Use a different port

If your server does not use the default port, add the port after the hostname, like this: `db.example.com:3307`.

| Database type | Default port |
|---|---|
| MySQL/MariaDB | `3306` |
| PostgreSQL | `5432` |
| ODBC | `1433` |

## Remember the connection

In Pro, turn on **Save Remote Information** in [Settings](SETTINGS_DLG_EN.md). CertStudio then remembers the database type, hostname, database name and username. It does not save the password.

!!! note
    If you save a hostname that includes a port, check the fields the next time you open the dialog. The saved values may not be filled in correctly.

## Common problems

| Message | What to check |
|---|---|
| *Database is already open* | Choose **File > Logout** first. |
| *failed to connect to the database* | Check the hostname, port, username and password. Also check the firewall and that the server accepts remote logins. |
| *Password is incorrect* | This is the private key password set in CertStudio, not the database password. |

## Related guides

- [Main window](MAINWINDOW_EN.md)
- [Settings](SETTINGS_DLG_EN.md)
- [Private key password](SET_PASS_DLG_EN.md)
