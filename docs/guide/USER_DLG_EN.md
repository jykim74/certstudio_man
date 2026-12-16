---
title: "Register a User for Certificate Enrollment"
description: "Register users in CertStudio and create the reference number and authentication code used to request certificates through the CMP service."
---

# Register User

Use this dialog to save information about a person or device that needs a certificate. You can also create a **reference number** and an **authentication code**. A CMP client uses these two values to prove who it is when it asks the [CA Service](CA_SERVICE_DLG_EN.md) for a certificate.

Open it from **Tools > Register User** (`Shift+F4`), or right-click **User** in the tree.

![Register a user dialog with name, SSN, email, RefNum and AuthCode](../images/user_dlg.png)

## Register a user

1. Enter the **Name**, **SSN** and **Email**. All three are required.
2. Keep the **Status** as **Register** for a new user.
3. Click **RefNum** to create a reference number.
4. Click **AuthCode** to create a random authentication code.
5. Click **OK**.

The user appears in the **User** list.

## Fields and buttons

| Item | Description |
|---|---|
| **Name** | Name of the user or device. |
| **SSN** | An ID that identifies the user. |
| **Email** | Email address. |
| **Status** | **Invalid**, **Register**, **Issue** or **Stop**. |
| **RefNum** | Reference number. Click the button to create one, or type your own. |
| **AuthCode** | Authentication code. Click the button to create one, or type your own. |

!!! warning "Protect personal data"
    You do not have to enter a real social security number. An employee number or device ID works too. User information is personal data, so keep the database in a safe place.

## Use the RefNum and AuthCode

1. Give both values to the user in a safe way. Treat the **AuthCode** like a password.
2. Start the [CA Service](CA_SERVICE_DLG_EN.md).
3. The user enters the values in a CMP client. CertStudio finds the user by **RefNum** and checks the **AuthCode**.

You can leave both fields empty if the user will not use CMP.

## Change or delete a user

Select **User** in the tree, right-click the user in the list and choose **Modify User** or **Delete User**.

!!! note
    When you modify a user, check **Status** before you click **OK**. The dialog always starts with **Register** selected.

## Common problems

| Message | What to do |
|---|---|
| *Enter a name*, *Enter an SSN* or *Enter an email* | Fill in the missing field. |
| The CMP client cannot sign in | Check that the RefNum and AuthCode in the client match the user exactly. |

## Related guides

- [CA Service](CA_SERVICE_DLG_EN.md)
- [Main window](MAINWINDOW_EN.md)
