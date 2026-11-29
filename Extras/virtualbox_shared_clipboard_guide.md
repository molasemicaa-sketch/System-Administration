# Enabling Copy and Paste (Shared Clipboard) in VirtualBox

This guide explains how to enable bidirectional copy and paste between your host machine and a Windows guest virtual machine (`CLIENT01`) in Oracle VM VirtualBox.

## Prerequisites

* Oracle VM VirtualBox installed on the host machine.
* A Windows guest VM (`CLIENT01`).
* **VirtualBox Guest Additions** installed on the guest VM. *(The Shared Clipboard feature will not work without Guest Additions).*

---

## Step 1: Verify VirtualBox Guest Additions

If you have not already installed Guest Additions:

1. Start `CLIENT01` and log in.
2. In the top menu bar of the VirtualBox window, click **Devices** > **Insert Guest Additions CD Image...**
3. Open **File Explorer** (`Win + E`), go to **This PC**, and open the **VirtualBox Guest Additions** CD drive.
4. Run **`VBoxWindowsAdditions.exe`**, follow the installation prompts, and **restart** the VM.

---

## Step 2: Enable Shared Clipboard

You can enable the Shared Clipboard either while the VM is running or from the VM's settings menu while it is powered off.

### Option A: While the VM is Running (Quickest)

1. In the top menu bar of the running VirtualBox window, click **Devices**.
2. Hover over **Shared Clipboard**.
3. Select your preferred mode:
   * **Bidirectional** *(Recommended)*: Copy and paste in both directions (Host $\leftrightarrow$ Guest).
   * **Host to Guest**: Copy from your host machine and paste into the VM only.
   * **Guest to Host**: Copy from the VM and paste into your host machine only.
   * **Disabled**: Turns off clipboard sharing.

### Option B: From VirtualBox Manager Settings

1. Select `CLIENT01` in **VirtualBox Manager**.
2. Click **Settings** (gear icon) > **General**.
3. Open the **Advanced** tab.
4. Change the **Shared Clipboard** dropdown to **Bidirectional** (or your preferred direction).
5. Click **OK** to save.

*(Optional: While in this menu, you can also enable **Drag'n'Drop** to drag files directly between the host and guest windows).*

---

## What Can Be Copied?

* **Supported:** Plain text, formatted text, code snippets, and file paths.
* **Not Supported:** Copying and pasting actual files/folders directly via `Ctrl + C` / `Ctrl + V` is generally not supported across the VirtualBox Shared Clipboard. Use **Shared Folders** or **Drag'n'Drop** for file transfers.

---

## Troubleshooting Copy and Paste

If copy and paste stops working or fails to initialize after enabling it, try the following steps inside the Windows guest VM:

### 1. Restart the VirtualBox Tray Process (`VBoxTray.exe`)
The `VBoxTray.exe` background process handles clipboard synchronization in Windows guests. Sometimes it hangs or fails to start properly.

1. Press `Ctrl + Shift + Esc` inside the VM to open **Task Manager**.
2. Go to the **Details** tab (or **Processes**).
3. Find **`VBoxTray.exe`**, right-click it, and select **End task**.
4. In Task Manager, click **File** > **Run new task** (or **Run new task** button in Windows 11).
5. Type the following path and press **Enter**:
   ```text
   C:\Windows\System32\VBoxTray.exe
   ```

### 2. Toggle the Clipboard Setting
Sometimes VirtualBox needs to re-initialize the clipboard hook:
1. Click **Devices** > **Shared Clipboard** > **Disabled**.
2. Wait 2 seconds, then click **Devices** > **Shared Clipboard** > **Bidirectional**.

### 3. Check Host Clipboard Managers
Third-party clipboard managers or remote desktop tools (like RDP, AnyDesk, or Windows Clipboard History syncing across devices) on your host machine can occasionally lock the clipboard and block VirtualBox from reading it. Temporarily pausing them can resolve conflicts.

### 4. Reinstall Guest Additions After VirtualBox Updates
If you recently updated VirtualBox on your host machine, your Guest Additions inside the VM may be out of date. Re-run `VBoxWindowsAdditions.exe` (Step 1) to match the host version.