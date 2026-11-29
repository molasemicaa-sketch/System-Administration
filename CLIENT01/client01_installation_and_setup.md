# CLIENT01 Installation and Initial Set-Up

## Project Purpose
This guide documents the step-by-step installation and initial configuration of **CLIENT01**, a Windows 11 Pro virtual workstation deployed within a VirtualBox homelab environment. The primary purpose of this setup is to prepare a dedicated client machine capable of joining a Windows Server 2025 Active Directory domain (`hushandhashed.internal`) over a host-only network for enterprise administration, security testing, and homelab management.

---

## Network Architecture Overview
* **Domain Controller (`DC01`):** Windows Server 2025 | IP: `192.168.56.10` | Domain: `hushandhashed.internal`
* **Client Workstation (`CLIENT01`):** Windows 11 Pro | Planned IP: `192.168.56.20` | Role: Domain-joined workstation
* **Connection:** VirtualBox Host-only Network

---

## 1. Prerequisites & Media Download
1. Download the official **Windows 11 Disk Image (ISO) for x64 devices** (multi-edition ISO) from the [Microsoft Software Download page](https://www.microsoft.com/en-us/software-download/windows11).
2. Ensure Oracle VirtualBox is installed on your host machine.

---

## 2. Virtual Machine Specifications
Configure the virtual machine with the following baseline hardware and system settings:

| Setting | Configuration |
| :--- | :--- |
| **VM Name** | `CLIENT01` |
| **OS** | Windows 11 Pro (64-bit) |
| **RAM** | 4096 MB |
| **CPU** | 3 cores *(Note: Set to 3 cores rather than 2 to prevent installation errors per Microsoft documentation)* |
| **Storage** | 80 GB (VDI - VirtualBox Disk Image) |
| **Firmware** | EFI (`Use UEFI` enabled) |
| **TPM** | 2.0 |
| **Network** | NAT + Host-only |

---

## 3. Creating & Configuring the VM in VirtualBox

### Initial Creation
1. Open VirtualBox and create a new Virtual Machine with the following details:
   * **Name:** `CLIENT01`
   * **ISO Image:** Select your downloaded Windows 11 `.iso` file
   * **Type:** Microsoft Windows
   * **Version:** Windows 11 (64-bit)
2. Ensure **Proceed with Unattended Installation** is unchecked so you can manually configure local accounts and domain-join options.
3. Create a **New Virtual Hard Disk** set to **80.00 GB** using the **VDI** format.

### System & Network Settings
Open the VM **Settings** (Expert mode) and adjust the following:
1. **System > Motherboard:** Ensure **Enable EFI** is checked.
2. **System > Processor:** Set the **Number of CPUs** to `3` (100% processing cap).
3. **Network > Adapter 1:** 
   * Check **Enable Network Adapter**
   * **Attached to:** `NAT`
4. **Network > Adapter 2:** 
   * Check **Enable Network Adapter**
   * **Attached to:** `Host-only Adapter`
   * **Name:** `VirtualBox Host-Only Ethernet Adapter`
5. Click **OK** to save all settings.

---

## 4. Windows 11 Installation
1. Start the `CLIENT01` virtual machine to boot from the Windows 11 ISO.
2. **Setup Option:** Select **Install Windows 11** and check the box agreeing that files, apps, and settings will be deleted.
3. **Product Key:** Enter an existing product key or click **I don't have a product key** to skip this step for now.
4. **Select Image:** Choose **Windows 11 Pro** from the operating system list and click **Next**.
5. Wait for the installation process to complete (the VM will restart several times).

---

## 5. Initial Out-of-Box Experience (OOBE) Set-Up
Once Windows 11 finishes installing, complete the initial device configuration:

1. **Name Your Device:** Enter `CLIENT01` as the device name and click **Next** (the system will restart to apply the name).
2. **Set Up Type:** Select **Set up for work or school** and click **Next**.
3. **Bypass Microsoft Account:** 
   * On the Sign-in screen, click **Sign-in options**.
   * Select **Domain join instead** to create a local administrator account.
4. **Create Local Account:**
   * **Name:** Enter `ClientAdmin` (or your preferred local admin username).
   * **Password:** Enter and confirm a strong password, then complete the security questions.
5. **Privacy Settings:** Toggle **off** all telemetry and personalized offer settings, then click **Accept**.

Once finalized, Windows will load the desktop environment, and `CLIENT01` will be ready for static IP assignment and joining the `hushandhashed.internal` domain.