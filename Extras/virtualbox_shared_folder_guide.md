# Transferring Files Between Host and VM Using a Shared Folder (VirtualBox)

This guide covers how to set up and access a shared folder between your host machine and a Windows guest virtual machine (`CLIENT01`) in Oracle VM VirtualBox.

> **Note on Terminology:** In a standard Windows Server environment, a shared folder is a network directory shared via the **SMB protocol**. In VirtualBox, **Shared Folders** are a hypervisor feature that exposes a directory on your host OS directly to the guest OS using a virtual network path (`\\VBOXSVR\`), bypassing standard network configuration.

## Prerequisites

* Oracle VM VirtualBox installed on the host machine.
* A Windows guest VM (referred to as `CLIENT01` in this guide).
* An existing folder on your host machine that you want to share.

## Step 1: Install VirtualBox Guest Additions

VirtualBox Shared Folders require **VirtualBox Guest Additions** to be installed inside the guest operating system.

While `CLIENT01` is running:

1. Open the VirtualBox VM window.
2. Click **Devices** in the top menu bar.
3. Select **Insert Guest Additions CD Image...**
4. Inside Windows (`CLIENT01`), open **File Explorer** (`Win + E`) and select **This PC**.
5. Open the **VirtualBox Guest Additions** CD drive.
6. Double-click **`VBoxWindowsAdditions.exe`**.
7. Follow the installation wizard, accept the default prompts, and allow any driver installations.
8. **Restart** `CLIENT01` to complete the installation.

## Step 2: Configure the Shared Folder for CLIENT01

After restarting, **shut down** `CLIENT01` completely (do not just save the machine state).

In **VirtualBox Manager**:

1. Select `CLIENT01` from the VM list.
2. Click **Settings** (the gear icon).
3. Select **Shared Folders** in the left sidebar.
4. Click the **Add Shared Folder** icon (folder with a green plus sign) on the right.

Enter the following configuration:

| Setting | Value | Description |
| :--- | :--- | :--- |
| **Folder Path** | *Path to host folder* | Browse to your existing shared folder on the host machine. |
| **Folder Name** | `shared` | The name the VM will use to identify the folder. |
| **Read-only** | Unchecked | Leave unchecked if you want the VM to write/edit files in the folder. |
| **Auto-mount** | Checked | Automatically mounts the folder when the VM boots. |
| **Make Permanent** | Checked | Saves the shared folder configuration across reboots. |

Click **OK** to save the folder settings, and **OK** again to close VM Settings.

## Step 3: Access the Shared Folder (GUI)

1. Start `CLIENT01`.
2. Open **File Explorer** (`Win + E`).
3. Click the address bar at the top, type the following path, and press **Enter**:

   ```text
   \\VBOXSVR\shared
   ```

   *(Replace `shared` with your chosen Folder Name if you used a different one. Because **Auto-mount** was checked, it may also appear automatically as a mapped network drive under **This PC**).*

## Step 4: Transfer Data via Terminal (PowerShell)

If VirtualBox's bidirectional clipboard (Copy/Paste) is disabled or malfunctioning, you can use text files inside the shared folder to pass commands and outputs back and forth using **PowerShell**.

### 1. Read commands or text from the Host

Create a text file (e.g., `out.txt`) on your host machine inside the shared folder, paste your commands into it, and read it from the VM:

```powershell
Get-Content -Path "\\VBOXSVR\shared\out.txt"
```

*Tip: To copy the contents directly to your VM's clipboard, pipe it to `Set-Clipboard`:*

```powershell
Get-Content -Path "\\VBOXSVR\shared\out.txt" | Set-Clipboard
```

### 2. Send text or command output to the Host

To send specific text from the VM back to the host, place it inside the quotes (use standard straight quotes `"`):

```powershell
"Paste your output text here" | Out-File -FilePath "\\VBOXSVR\shared\send.txt" -Encoding utf8
```

*Tip: You can also pipe the direct output of a command straight to a file without copying and pasting:*

```powershell
ipconfig /all | Out-File -FilePath "\\VBOXSVR\shared\network_info.txt" -Encoding utf8
```

### 3. Record an entire PowerShell session

If you want to log all commands you run and their outputs directly to your host machine for documentation or troubleshooting:

**Start recording:**

```powershell
Start-Transcript -Path "\\VBOXSVR\shared\session.txt" -Append
```

*(The `-Append` flag ensures new sessions are added to the bottom of the file rather than overwriting previous logs).*

**Stop recording:**

```powershell
Stop-Transcript
```

## Beyond Text Transfer: Additional Use Cases & Limits

Because a shared folder mounts a host directory as a file system path inside the guest, it behaves like a normal folder and supports **any file type**.

### Common Use Cases

* **Transfer binary and large files:** Move `.exe` or `.msi` installers, `.iso` disk images, `.pcap`/`.pcapng` packet captures, `.zip` archives, scripts, documents, images, and videos between the host and VM.
* **Run tools or scripts directly:** Execute standalone utilities, installers, or PowerShell/Bash scripts stored in the shared folder without copying them first (or copy them locally to the VM when you need faster disk I/O).
* **Share data across multiple VMs:** Point two or more VMs at the same host folder so they can exchange files or logs through a common staging directory.
* **Use native Windows SMB shares over the virtual network:** If you share a folder natively from Windows (via SMB) rather than using VirtualBox Guest Additions, network clients on the same virtual network segment can access it over TCP port 445—useful when testing network permissions or working with guests that do not have Guest Additions installed.

### Practical Limits & Security Considerations

* **Performance:** VirtualBox shared folders rely on Guest Additions and host filesystem I/O, making them slower than local VM storage for heavy database writes, compiling large projects, or running live VMs.
* **Permissions & file locks:** If a file is currently open or locked by an application on either the host or guest—or if **Read-only** is enabled in VirtualBox—edits or overwrites from the other side may fail.
* **Security in lab environments:** Any process inside the guest with access to `\\VBOXSVR\shared` can read or modify files in that host directory (unless marked **Read-only**). Always use a dedicated staging folder rather than pointing it at sensitive personal directories on your host.

## Troubleshooting

* **`\\VBOXSVR\shared` is not accessible:** Ensure VirtualBox Guest Additions are installed properly and that you rebooted the VM afterward. Verify that the **Folder Name** in VirtualBox Settings matches the path you are typing.
* **Copy/Paste not working:** If you want to enable native copy/paste without using text files, go to **Devices > Shared Clipboard > Bidirectional** in the top menu of the running VM window.