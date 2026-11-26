---
title: Block User from Installing WPS Office
category: Security & Access Control
author: Admin
date: 2026-11-26
---

# Block User from Installing WPS Office

Standard procedure for restricting standard user permissions on the Kingsoft directory to prevent unauthorized WPS Office installations.

## 1. Directory Navigation

* **Target Path:** Navigate to `C:\Kingsoft` in File Explorer. *(Note: Create the empty folder manually if it does not already exist).*

## 2. Restricting Folder Permissions

* **Step 1:** Right-click on the `Kingsoft` folder and select **Properties**.
* **Step 2:** Switch to the **Security** tab and click **Advanced**.
* **Step 3:** Click **Disable inheritance** at the bottom of the window.
* **Step 4:** Select **Remove all inherited permissions from this object** when prompted.
* **Step 5:** Click **Apply** and **OK** to save and enforce the restriction.