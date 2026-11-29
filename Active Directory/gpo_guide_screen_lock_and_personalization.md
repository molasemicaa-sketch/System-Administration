# Group Policy Objects (GPO): Screen Lock and Personalization

**Group Policy Objects (GPO)** are collections of configuration and security settings in Microsoft Windows and Active Directory that control how computer and user accounts behave across a network.

> **⚠️ Prerequisites:** 
> * Ensure both **DC01** (Domain Controller) and **CLIENT01** (Windows 11 Pro client) are powered on and running.
> * **Take a snapshot** of both virtual machines (`DC01` and `CLIENT01`) before beginning this lab so you can easily revert changes if needed.

---

## Part 1: Verify GPO Tools on the Domain Controller (`DC01`)

1. Log in to **DC01**.
2. Open **PowerShell as Administrator**.
3. Run the following commands to verify that the Group Policy Management Console (GPMC) feature and PowerShell module are installed:

```powershell
Get-WindowsFeature GPMC | Format-Table Name,InstallState -AutoSize
Get-Module -ListAvailable GroupPolicy | Select-Object Name,Version
```

**Expected Output:**
```text
Name InstallState
---- ------------
GPMC    Installed

Name        Version
----        -------
GroupPolicy 1.0.0.0
```

---

## Part 2: Install RSAT Group Policy Tools on the Client (`CLIENT01`)

1. Switch to **CLIENT01** and log in as a Domain Administrator:
   * **Username:** `HUSHANDHASHED\Administrator` *(Note: Replace `HUSHANDHASHED` with your actual domain name if different).*
2. Open **PowerShell as Administrator**.
3. Check if the Remote Server Administration Tools (RSAT) for Group Policy are already installed:

```powershell
Get-WindowsCapability -Online | Where-Object Name -like "Rsat.GroupPolicy.Management.Tools*" | Select-Object Name,State
```
*(Look for `State : NotPresent`)*

4. Install the RSAT Group Policy Management tools:

```powershell
Add-WindowsCapability -Online -Name Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0
```

**Expected Output:**
```text
Online        : True
RestartNeeded : False
```
*Wait for the installation process to finish.*

5. Verify the installation and confirm the `GroupPolicy` module is available:

```powershell
Get-WindowsCapability -Online | Where-Object Name -like "Rsat.GroupPolicy.Management.Tools*" | Select-Object Name,State
Get-Module -ListAvailable GroupPolicy | Select-Object Name,Version
```
*(Confirm that the capability state now shows `State : Installed`).*

6. Launch the Group Policy Management Console directly from PowerShell:

```powershell
gpmc.msc
```

---

## Part 3: Configure Computer Inactivity Screen Lock Policy

In this section, you will create a computer-level policy to automatically lock workstations after 10 minutes of inactivity.

### 1. Navigate Your Active Directory Forest
In the **Group Policy Management** window, expand the left-hand navigation tree to view your organizational units (OUs):
```text
Forest: hushandhashed.internal
└── Domains
    └── hushandhashed.internal
        └── HushAndHashed
            ├── Departments
            ├── Groups
            └── Computers
```

### 2. Create and Link the GPO
1. Right-click on the **Computers** OU.
2. Select **Create a GPO in this domain, and Link it here...**
3. Configure the new GPO details:
   * **Name:** `GPO-Workstation-ScreenLock`
   * **Source Starter GPO:** `(none)`
4. Click **OK**.

### 3. Edit the Security Policy
1. Expand **HushAndHashed** > **Computers**.
2. Right-click **GPO-Workstation-ScreenLock** and select **Edit**.
3. In the Group Policy Management Editor, navigate to:
   ```text
   Computer Configuration
   └── Policies
       └── Windows Settings
           └── Security Settings
               └── Local Policies
                   └── Security Options
   ```
4. In the right-hand pane, double-click **Interactive logon: Machine inactivity limit**.
5. Configure the setting as follows:

| Setting | Value |
| :--- | :--- |
| **Define this policy setting** | Checked |
| **Machine will be locked after** | `600` seconds *(10 minutes)* |

6. Click **Apply**, then **OK**, and close the Group Policy Management Editor.

### 4. Apply the Computer Policy
Run the following commands in an elevated PowerShell prompt on `CLIENT01` to force a policy update and restart the machine:

```powershell
gpupdate /target:computer /force
Restart-Computer
```

---

## Part 4: Configure User Screen Saver Policy

Once `CLIENT01` restarts and you log back in as `HUSHANDHASHED\Administrator`, create a user-level policy to enforce a password-protected screen saver for users in the **Departments** OU.

### 1. Create and Link the GPO
1. Open Group Policy Management (`gpmc.msc`).
2. Navigate to:
   ```text
   Forest: hushandhashed.internal
   └── Domains
       └── hushandhashed.internal
           └── HushAndHashed
               └── Departments
   ```
3. Right-click on the **Departments** OU and select **Create a GPO in this domain, and Link it here...**
4. Configure the new GPO details:
   * **Name:** `GPO-User-ScreenSaver`
   * **Source Starter GPO:** `(none)`
5. Click **OK**.

### 2. Configure Screen Saver Settings
1. Right-click **GPO-User-ScreenSaver** and select **Edit**.
2. In the Group Policy Management Editor, navigate to:
   ```text
   User Configuration
   └── Policies
       └── Administrative Templates
           └── Control Panel
               └── Personalization
   ```
3. Configure the following four policies in the right-hand pane (click **Apply** and **OK** for each):

| Policy Name | State | Configuration / Options |
| :--- | :--- | :--- |
| **Enable screen saver** | Enabled | *(No additional options)* |
| **Screen saver timeout** | Enabled | `600` seconds *(10 minutes)* |
| **Password protect the screen saver** | Enabled | *(No additional options)* |
| **Force specific screen saver** | Enabled | **Screen saver executable name:** `scrnsave.scr` |

4. Close the Group Policy Management Editor.

---

## Part 5: Apply and Verify All Policies

1. Open **PowerShell as Administrator** on `CLIENT01`.
2. Force a full Group Policy update (both Computer and User configurations) and restart the computer:

```powershell
gpupdate /force
Restart-Computer
```

3. After the computer restarts and you log back in, open PowerShell/Command Prompt and run the Resultant Set of Policy command to verify your new GPOs are applied:

```powershell
gpresult /r
```
*(Look under **Applied Group Policy Objects** in both the Computer Settings and User Settings sections to confirm `GPO-Workstation-ScreenLock` and `GPO-User-ScreenSaver` are listed).*