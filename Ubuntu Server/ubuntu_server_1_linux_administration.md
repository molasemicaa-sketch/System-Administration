# LINUX ADMINISTRATION

## Step 1. Learn basic Linux commands
Now let's practice some commands used by system administrators.

Type these one after the other:

| Command | Purpose |
| :--- | :--- |
| `whoami` | Displays your username |
| `hostname` | Displays your server name |
| `pwd` | Shows your current directory |
| `ls` | Lists files and folders |
| `date` | Displays the system date and time |
| `free -h` | Displays RAM usage |
| `df -h` | Displays disk usage |

## Step 2. Make a homelab folder
Type `mkdir Homelab` then `ls` to see if it exists.

Type `cd homelab` to go inside the folder, then create an empty text file using `touch notes.txt`.

Check connection again using `ip addr` and `ping -c 4 google.com`.

---

# Networking and SSH Configuration
Our goal is to control Ubuntu Server from a Windows 11 computer without having to open the VirtualBox console every time.

### 1. Understand what we're building
* **Windows 11 – Your main computer:** We'll use Windows PowerShell.
* **SSH connection:** Secure Shell – TCP port 2222.
* **Ubuntu Server – VirtualBox:** Guest SSH port 22 (`10.0.2.15`).

**What is SSH?**
SSH stands for Secure Shell. It allows an administrator to:
* Access another computer remotely.
* Execute Linux commands.
* Manage user accounts.
* Configure servers.
* Troubleshoot network problems.
* Transfer files securely.

For example, you can sit at your Windows desktop and administer Ubuntu as if you were using its terminal directly.

### 2. Check whether SSH is installed
Open the VirtualBox Ubuntu terminal and enter:
```bash
sudo systemctl status ssh
```

If it says `"Unit ssh.service could not be found."`, run:
```bash
sudo apt update
sudo apt install openssh-server -y
```

### 3. Enable SSH
Enable SSH by typing:
```bash
sudo systemctl enable --now ssh
```

Check the SSH status again (`sudo systemctl status ssh`) to confirm it is active and running.

---

# NETWORK CONFIGURATION

### 1. Power off VM
Power off the VM using:
```bash
sudo poweroff
```

### 2. Configure the network
In VirtualBox Manager:
1. Select **UBUNTU-SERVER-01**.
2. Click **Settings**.
3. Select **Network**.
4. Under **Adapter 1**, confirm **Attached to:** is set to **NAT**.
5. Expand **Advanced** and click **Port Forwarding**.
6. Add a new rule with the following details (leave Guest IP blank):
   * **Name:** SSH
   * **Protocol:** TCP
   * **Host IP:** `127.0.0.1`
   * **Host Port:** `2222`
   * **Guest IP:** *(Leave blank)*
   * **Guest Port:** `22`

---

# LINKING WITH WINDOWS

### 1. Connect via PowerShell
Start Ubuntu again. Press the Windows key, search for **PowerShell**, and open **Windows PowerShell**.

Enter the following command (replace `yourusername` with whatever appears when you run the `whoami` command) and enter your machine's password:
```powershell
ssh -p 2222 yourusername@127.0.0.1
```
You should see a screen with `"Welcome to Ubuntu"` if it is successful.

### 2. Test basic commands
Type basic commands just to test if it’s working:
* `whoami`
* `hostname`
* `hostname -I` *(shows your server IP address)*

### 3. Check server resources
Type the following commands to check system resources:
* `free -h`
* `df -h`
* `uptime` *(Displays how long your server has been running and its system load)*

---

# CREATING DIRECTORIES
Enter the following commands to create and enter the folder:
```bash
mkdir -p ~/homelab/Administration
cd ~/Homelab/Administration
```

Create a text file, and enter `ls -l` to check if it exists:
```bash
touch server-inventory.txt
ls -l
```

---

# Linux User and Permission Management

### Create a user and group
1. Create a user by entering (you can press Enter to skip optional fields, or update the password later using `sudo passwd user`):
   ```bash
   sudo adduser username
   ```
2. Create an IT support group and add the user to it:
   ```bash
   id gehlee
   getent passwd gehlee
   sudo groupadd itsupport
   sudo usermod -aG itsupport gehlee
   groups gehlee
   ```

### Set file permissions
1. Create a practice folder:
   ```bash
   mkdir -p ~/Homelab/CompanyFiles
   ```
2. Create a sample file:
   ```bash
   echo "Confidential Company Information" > ~/Homelab/CompanyFiles/confidential.txt
   ```
3. Check permissions (`r` means read, `w` means write):
   ```bash
   ls -l ~/Homelab/CompanyFiles
   ```
4. Restrict access to the file owner and verify permissions:
   ```bash
   chmod 600 ~/homelab/CompanyFiles/confidential.txt
   ls -l ~/Homelab/CompanyFiles
   ```

### Configure group-based file access
1. Create the shared directory on PowerShell/SSH:
   ```bash
   sudo mkdir -p /srv/company/ITSupport
   ```
2. Assign the group as the folder owner:
   ```bash
   sudo chown -R root:itsupport /srv/company/ITSupport
   ```
3. Set folder permissions:
   ```bash
   sudo chmod 2770 /srv/company/ITSupport
   ```
4. Test access as Gehlee:
   ```bash
   sudo ls -ld /srv/company/ITSupport
   sudo -u gehlee ls -l /srv/company/ITSupport
   sudo ls -l /srv/company/ITSupport
   ```

### Test Gehlee’s admin access and monitor logs
Use the following commands:
* `sudo usermod -aG sudo gehlee`
* `groups gehlee` *(The sudo group should no longer appear if removed.)*
* `sudo -l -U gehlee` *(Gehlee should no longer have permission to use sudo if revoked.)*
* `who` *(This shows users currently logged into the server.)*
* `w` *(This provides more information, including login sessions and system activity.)*
* `sudo journalctl -u ssh --since today` *(Look for SSH login events, connection attempts, and errors.)*
