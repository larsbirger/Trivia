# How to Add a File Server User via Webmin GUI

This guide walks through creating a new Linux system user and synchronizing them with Samba (SMB) completely within the TurnKey Linux Webmin interface.

---

## Step 1: Log in to Webmin
1. Open your web browser and navigate to `https://<your-server-ip>:12321/`
2. Accept any self-signed SSL certificate warnings if prompted.
3. Log in using the `root` username and your server's root password.

---

## Step 2: Create the Linux System User
1. In the left-hand navigation menu, expand **System** and click **Users and Groups**.
2. Click the **Create a new user** link above or below the user list.
3. Configure the **User Details**:
   * **Username:** Enter the desired login name (e.g., `jdoe`).
   * **User ID:** Leave set to **Automatic**.
   * **Real Name:** Enter the user's full name (optional).
   * **Home directory:** Leave set to **Automatic** (or specify a custom path if needed).
   * **Shell:** Leave as `/bin/bash` (or select `/usr/sbin/nologin` if you want to restrict them from SSH access while still allowing file sharing).
   * **Password:** Select **Normal password** and type their desired password.
4. *(Optional)* Under **Group Membership**, add the user to any secondary groups (such as `users` or `sambashare`) if your shared folders require specific group permissions.
5. Click **Create**.

> **Verification:** Confirm the newly created username appears in the **Local Users** table.

---

## Step 3: Convert & Authorize the User for Samba (File Sharing)
Because Samba maintains its own separate password database, you must sync the new Linux user to Samba within Webmin:

1. In the left-hand navigation menu, expand **Servers** and click **Samba Windows File Sharing**.
2. Scroll down to the bottom of the page and click **Convert Users** (or **Samba Users**, depending on your Webmin version).
3. If using **Convert Users**:
   * Select **Only listed users** and enter the new username (or select it from the user chooser icon).
   * Under **Password action**, select **Use this password** and enter the user's password again (Linux passwords are encrypted one-way and cannot be copied automatically).
   * Ensure **Update existing users** and **Add new users** are checked, then click **Convert Users**.
4. *(Alternative)* If using **Samba Users**:
   * Click the new username from the list.
   * Set the **Password** field to **New password** and enter the password.
   * Ensure **Account enabled** is checked, then click **Save**.

> **Verification:** Return to **Samba Windows File Sharing** > **Samba Users** and verify that the user is listed and active.

---

## Step 4: Grant Share Access (If Applicable)
If you are using custom shares instead of the default home directory share:
1. Go to **Servers** > **Samba Windows File Sharing**.
2. Click the name of the specific file share you want the user to access.
3. Click **Security and Access Control**.
4. Add the new username to the **Valid users** or **Read/write users** field.
5. Click **Save**, then return to the main Samba page and click **Restart Samba Servers** at the bottom.

---

## Step 5: Final Connection Test
1. On a client machine (Windows File Explorer, macOS Finder, or Linux file manager), connect to `\\<your-server-ip>` or `smb://<your-server-ip>`.
2. Log in with the newly created username and password to confirm read/write access.