# Creating an Ubuntu Server

1. Make sure that Virtualization is enabled: press `Ctrl + Shift + Esc` to open **Task Manager**, go to the **Performance** tab, and check that **Virtualization** is enabled.
2. Download VirtualBox from [VirtualBox.org](https://www.virtualbox.org/). Check your OS version and install it.
3. Download the Ubuntu Server ISO from [ubuntu.com/download/server](https://ubuntu.com/download/server).

---

## Creating the Virtual Machine

### Requirements

| Configuration | Setting |
| :--- | :--- |
| **Operating system** | Ubuntu Server LTS |
| **RAM** | 4096 MB |
| **CPU** | 2 cores |
| **Disk** | 30 GB |
| **Disk format** | VDI |
| **Allocation** | Dynamically allocated |
| **Network** | NAT |

### Step 1: Organize VM Storage
Before creating the VM, organize where VirtualBox stores your virtual machines:
1. Open **VirtualBox**.
2. Click **File**.
3. Select **Preferences** (or **Settings**, depending on your version).
4. Find **Default Machine Folder** under **General** and set it to your preferred location.

### Step 2: Create the VM
1. Click **New**.
2. Enter the following details:

| Field | Value |
| :--- | :--- |
| **Name** | `UBUNTU-SERVER-01` |
| **ISO Image** | Select your Ubuntu Server ISO |
| **Type** | Linux |
| **Version** | Ubuntu (64-bit) |

3. If you see an option called **Proceed with Unattended Installation**, disable (uncheck) it for this first installation. *(Why? We want to learn how to manually install Ubuntu instead of having VirtualBox automatically configure it.)*
4. Click **Next**.

### Step 3: Configure RAM and CPU
* Set **Base Memory** to `4096 MB`.
* Set **Number of CPUs** to `2`.

### Step 4: Create a Virtual Hard Disk
* Select **Create a New Virtual Hard Disk** (`30.00 GB`).
* **Disk file type:** `VDI (VirtualBox Disk Image)`.
* **Storage:** Dynamically Allocated (leave **Pre-allocate Full Size** unchecked).

### Step 5: Configure Network
* Open the VM **Settings** > **Network** > **Adapter 1**.
* Ensure **Enable Network Adapter** is checked and **Attached to** is set to `NAT`.

---

## Setting Up the VM

Run the VM and follow these steps:

* **Step 1:** Wait for the GRUB countdown to finish (or press `Enter` on **Try or Install Ubuntu Server**).
* **Step 2:** After the countdown, the installer initialization will begin. Wait for it to finish.
* **Step 3:** Select your **Language** (English is recommended) and confirm your **Keyboard configuration** (`English (US)`). Wait for the Ubuntu archive mirror configuration to finish loading (around 3 minutes), then select **Done**.
* **Step 4:** On the **Guided storage configuration** screen, select **Use an entire disk** and **Set up this disk as an LVM group**. Continue through the storage summary and confirm the destructive action.
* **Step 5:** Fill out the **Profile configuration** form. Make sure your server's name is `UBUNTU-SERVER-01` (note: your screenshot prompt mentions `UBUNTU-SEVER-01`, so adjust as preferred).
  * On the **Upgrade to Ubuntu Pro** screen, select **Skip for now**.
  * On the **SSH configuration** screen, check **Install OpenSSH server**.
* **Ejecting the ISO:** Once installation completes and you see *"Please remove the installation medium, then press ENTER:"*, shut down the VM first:
  1. Open VirtualBox Manager and select `UBUNTU-SERVER-01`.
  2. Click **Settings** > **Storage**.
  3. Under **Controller: IDE**, select the Ubuntu ISO, click the small CD icon on the right, and remove/eject the disk. *(If you don’t see the ISO there, it auto-ejected and that’s okay.)*
* **Step 6:** Start the machine again. It will bring you to the login screen—enter your username and password credentials.
* **Step 7:** Update your package list by running the following command and entering your password:
  ```bash
  sudo apt update
  ```
* **Step 8:** Upgrade your installed packages:
  ```bash
  sudo apt upgrade
  ```
* **Step 9:** Type `Y` and press `Enter` when prompted to continue, then wait for it to finish.
* **Step 10:** Check your Linux version:
  ```bash
  lsb_release -a
  ```
* **Step 11:** Check your network interface and IP address:
  ```bash
  ip addr
  ```
  Look for `enp0s3` and an IP address (something like `10.0.2.15`).
* **Step 12:** Test your internet connection:
  ```bash
  ping -c 4 google.com
  ```
  If successful, you will see 4 ICMP replies with response times.

Download the .docx file <a href="https://drive.google.com/drive/folders/1awBPssiAnnah1ZTO_9xbZDXFaXkG6hIN?usp=sharing">here</a>