# Build Windows Server Domain Controller

The objective is to build a simulated company network using Windows Server 2025 and Active Directory.

## 1. Download & Virtual Machine Setup

Download the Windows Server ISO from the [Windows Server 2025 | Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025).

1. **Create a new Virtual Machine:**
   - **VM Name:** `WINDOWS-SERVER-2025`
   - **OS Edition:** Windows Server 2025 Standard Evaluation
   - **Base Memory:** `4096 MB`
   - **Number of CPUs:** `2` (Enable EFI)
2. Start the machine and cancel mouse capture. *(Note: If stuck on a black screen, power it off, change the CPU count to `1`, and start it again).*
3. Select the ISO file when prompted by the boot alert box and wait for the installer to load.
4. Set the language to **English**.
5. In the **Select setup option** screen, select **Install Windows Server** and check **I agree everything will be deleted including files, apps, and settings**.
6. Select **Windows Server 2025 Standard Evaluation**.
7. Accept the license agreement.
8. From this point, click **Next** until you reach **Install**.

## 2. Initial Server Configuration (SConfig)

Once installed, configure the initial settings via SConfig:

- **Change PC name:** Select Option `2`, enter `DC01`, and restart (`Y`).

| Option | Setting |
| :--- | :--- |
| **1** | Workgroup *(leave for now)* |
| **2** | `DC01` |
| **4** | Remote management *(leave enabled)* |
| **5** | Download only |
| **10** | Required diagnostic data *(Enter `1`)* |

## 3. VirtualBox Network Configuration

Power off the machine and go to **VirtualBox Manager**:

1. Select `WINDOWS-SERVER-01` (or `WINDOWS-SERVER-2025`).
2. Click **Settings → Network**.
3. Select **Adapter 2** and check **Enable Network Adapter**.
4. Under **Attached to**, select **Host-only Adapter**.
5. Choose the available host-only network (usually `VirtualBox Host-Only Ethernet Adapter`).
6. Click **OK**.

### Configure Static IP Address

1. Start the machine again and select Option `8` (Network settings).
2. Go to PowerShell and type `ipconfig` to see what IP class your computer is using. *(The example below uses Class C).*
3. In SConfig Network Settings, select the adapter, enter `1`, then `S` for Static IP. Set your IP based on your class and leave the gateway blank:
   - **Static IP address:** `192.168.56.10`
   - **Subnet mask:** `255.255.255.0`
   - **Default gateway:** *(Blank)*
4. When back in the main SConfig window, enter `8` again to observe if the changes applied. If they didn't stick, hit Enter to return to the main screen and enter `15` to exit to PowerShell.

Run the following PowerShell commands to force the static IP configuration on `Ethernet 2`:

```powershell
# Disable DHCP on Ethernet 2
Set-NetIPInterface -InterfaceAlias "Ethernet 2" -AddressFamily IPv4 -Dhcp Disabled

# Remove the old DHCP address
Remove-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.56.101 -Confirm:$false

# Assign the permanent IP address
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.56.10 -PrefixLength 24

# Verify IP address
Get-NetIPAddress -InterfaceAlias "Ethernet 2" -AddressFamily IPv4

# Verify both network adapters
Get-NetIPConfiguration
```

## 4. Installing Active Directory Domain Services

Install the AD DS role and management tools:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### Create Your Active Directory Domain

```powershell
Install-ADDSForest -DomainName "corp.internal" -DomainNetbiosName "CORP" -InstallDNS
```
*(Note: In the lab setup, `hushandhashed.internal` / `HUSHANDHASHED` was used).*

> **Important Note on Domain Extensions:** Do **not** use `.example` as an extension, as Windows Server no longer accepts it.
> - **Acceptable Domain Extensions:** `.com`, `.org`, `.net`, `.internal`
> - **Unacceptable Extensions:** `.local`, `.corp`, `.lan`, `.home`, `.mail`, `.private`, `.example`

Wait for the installation to finish. Some warnings in yellow text might appear—this is normal. Give it 5–15 minutes until the server automatically restarts.

### Verify Installation & DNS

Make sure everything is working before building the company network:

```powershell
# Verify domain details and essential services
Get-ADDomain | Format-List DNSRoot,NetBIOSName,DomainMode
Get-Service NTDS,DNS,Netlogon,KDC

# Verify that the forest created its DNS zones correctly
Get-DnsServerZone | Format-Table ZoneName,ZoneType,IsDsIntegrated,ReplicationScope -AutoSize
nslookup -type=SRV _ldap._tcp.dc._msdcs.hushandhashed.internal 192.168.56.10
```

## 5. Create Organizational Units (OUs)

Run the following PowerShell script to create the company OU hierarchy:

```powershell
$domainDN = (Get-ADDomain).DistinguishedName

New-ADOrganizationalUnit -Name "HushAndHashed" `
    -Path $domainDN `
    -ProtectedFromAccidentalDeletion $true

$companyOU = "OU=HushAndHashed,$domainDN"

New-ADOrganizationalUnit -Name "Departments" -Path $companyOU -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Groups" -Path $companyOU -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Computers" -Path $companyOU -ProtectedFromAccidentalDeletion $true

$departmentOU = "OU=Departments,$companyOU"

foreach ($department in @("HR","IT","Finance","Management")) {
    New-ADOrganizationalUnit -Name $department `
        -Path $departmentOU `
        -ProtectedFromAccidentalDeletion $true
}
```

Verify the created OUs:

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name,DistinguishedName |
Format-Table -AutoSize
```

## 6. Create Employee Accounts

| Employee | Username | Department | Group |
| :--- | :--- | :--- | :--- |
| Olivia Reyes | `oreyes` | HR | `GG_HR` |
| Ethan Cruz | `ecruz` | IT | `GG_IT` |
| Felix Santos | `fsantos` | Finance | `GG_Finance` |
| Mia Garcia | `mgarcia` | Management | `GG_Management` |

Run the following script to create the employee accounts and assign them to their department groups *(Make sure each password is 7–8 characters and meets complexity requirements, e.g., `Abc@1234`)*:

```powershell
$domain = Get-ADDomain
$users = @(
    @{First="Olivia"; Last="Reyes"; Sam="oreyes"; Dept="HR"; Group="GG_HR"; Title="HR Assistant"},
    @{First="Ethan"; Last="Cruz"; Sam="ecruz"; Dept="IT"; Group="GG_IT"; Title="IT Support Technician"},
    @{First="Felix"; Last="Santos"; Sam="fsantos"; Dept="Finance"; Group="GG_Finance"; Title="Finance Assistant"},
    @{First="Mia"; Last="Garcia"; Sam="mgarcia"; Dept="Management"; Group="GG_Management"; Title="Department Manager"}
)

foreach ($user in $users) {
    Write-Host "Creating account for $($user.First) $($user.Last)"
    $password = Read-Host "Enter temporary password for $($user.Sam)" -AsSecureString
    $userOU = "OU=$($user.Dept),OU=Departments,OU=HushAndHashed,$($domain.DistinguishedName)"
    New-ADUser `
        -Name "$($user.First) $($user.Last)" `
        -GivenName $user.First `
        -Surname $user.Last `
        -SamAccountName $user.Sam `
        -UserPrincipalName "$($user.Sam)@$($domain.DNSRoot)" `
        -Department $user.Dept `
        -Title $user.Title `
        -Path $userOU `
        -AccountPassword $password `
        -Enabled $true `
        -ChangePasswordAtLogon $true
    Add-ADGroupMember -Identity $user.Group -Members $user.Sam
    Write-Host "Successfully created $($user.Sam)" -ForegroundColor Green
}
```

Verify that the users were created and that everyone is enabled:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Departments,OU=HushAndHashed,$((Get-ADDomain).DistinguishedName)" -Properties Department,Title |
Format-Table Name,SamAccountName,Department,Title -AutoSize

$accounts = @("oreyes","ecruz","fsantos","mgarcia")
$results = foreach ($sam in $accounts) {
    $user = Get-ADUser -Identity $sam -Properties Enabled,Department
    [PSCustomObject]@{
        Name       = $user.Name
        Username   = $user.SamAccountName
        Department = $user.Department
        Enabled    = $user.Enabled
    }
}
$results | Format-Table -AutoSize
```

---

# Project Summary: Windows Server 2025 Active Directory Homelab

- **Company:** HushAndHashed
- **Virtualization platform:** Oracle VirtualBox
- **Server operating system:** Windows Server 2025 Standard Evaluation
- **Current project status:** Active Directory successfully installed and configured

## 1. Project Overview

The objective is to build a simulated company network using Windows Server 2025 and Active Directory. The environment will eventually include:

- A Windows Server 2025 Domain Controller
- Active Directory Domain Services (AD DS)
- DNS Server
- Company Organizational Units (OUs)
- Department security groups
- Employee accounts
- A Windows 11 client computer joined to the domain
- PowerShell automation for employee onboarding

## 2. VirtualBox Network Configuration

Configured two network adapters on the Windows Server VM:

| Network adapter | IP address | Purpose |
| :--- | :--- | :--- |
| `Ethernet` | `10.0.2.15` | NAT / Internet |
| `Ethernet 2` | `192.168.56.10` | Host-only / Lab network |

- **Host-only adapter configuration:**
  - **Static IP:** `192.168.56.10`
  - **Subnet mask:** `255.255.255.0`
  - **Default gateway:** Blank
  - **DNS server:** `192.168.56.10`
- **DNS client configuration:**
  - **Ethernet DNS:** `192.168.56.10`
  - **Ethernet 2 DNS:** `192.168.56.10`
  - **Ethernet DNS registration:** Disabled
  - **Ethernet 2 DNS registration:** Enabled
- Also configured the DNS Server to listen on `192.168.56.10` instead of all network interfaces.

## 3. Initial Active Directory Installation and DNS Problem

- **Domain first attempt:** `hushandhashed.example`
- AD DS installed successfully, but DNS configuration failed during Domain Controller promotion.
- The promotion log (`dcpromoui.log`) revealed:
  - AD DS promotion completed successfully.
  - DNS Server service installed successfully.
  - DNS zone configuration failed (`Error: DnsRpcError 123`, `Windows error: 0x8007007B`).
  - The DNS zones were not created correctly, preventing Active Directory from resolving its LDAP service records.

### Troubleshooting Performed

We investigated the DNS Server service status, DNS application partitions, Active Directory synchronization, DNS event logs, DNS database directory and permissions, DNS listening addresses, and DNS zone creation using PowerShell and `dnscmd`.

| Test zone | Result |
| :--- | :--- |
| `zonecheck.contoso.com` | Successful |
| `ad-zone-probe.contoso.com` | Successful |
| `hushandhashed.contoso.com` | Successful |
| `suffixprobe.example` | Error 123 |
| `probe.hushandhashed.example` | Error 123 |
| `suffixprobe.internal` | Successful |

These tests revealed a repeatable problem with `.example` names in the Windows Server DNS environment, so the domain extension was replaced with `.internal`.

### Demotion and Recovery

- Before rebuilding, a VirtualBox snapshot (`Before-Rebuilding-AD-Forest`) was created.
- Verified that `DC01` was the only Domain Controller, tested demotion prerequisites, and successfully demoted the old Domain Controller.
- After restarting:
  - **Computer name:** `DC01`
  - **Domain membership:** `WORKGROUP`
  - **PartOfDomain:** `False`
- Retained the Windows Server installation and network configuration.

## 4. Successful Active Directory Installation

- **Replacement domain:** `hushandhashed.internal`

| Configuration | Value |
| :--- | :--- |
| **Server name** | `DC01` |
| **Domain** | `hushandhashed.internal` |
| **NetBIOS name** | `HUSHANDHASHED` |
| **Server IP** | `192.168.56.10` |
| **DNS server** | `192.168.56.10` |
| **Domain functional level** | `Windows2025Domain` |

The forest prerequisite test completed successfully. Ran `Install-ADDSForest`, supplied a new DSRM recovery password, confirmed the installation, and allowed Windows Server to restart.

### Verified Services

| Service | Status |
| :--- | :--- |
| **DNS Server** | Running |
| **Kerberos KDC** | Running |
| **Netlogon** | Running |
| **Active Directory DS (NTDS)** | Running |

### DNS Verification

The following two DNS zones were successfully created:
- `hushandhashed.internal` — Domain replication scope.
- `_msdcs.hushandhashed.internal` — Forest replication scope.

Running `nslookup -type=SRV _ldap._tcp.dc._msdcs.hushandhashed.internal 192.168.56.10` successfully resolved to:
- **Domain Controller:** `dc01.hushandhashed.internal`
- **IP address:** `192.168.56.10`
- **LDAP port:** `389`

## 5. Organizational Unit Structure

```text
hushandhashed.internal
│
├── Domain Controllers
│
└── HushAndHashed
    │
    ├── Departments
    │   ├── HR
    │   ├── IT
    │   ├── Finance
    │   └── Management
    │
    ├── Groups
    │
    └── Computers
```

All eight company OUs were successfully created, while the built-in `Domain Controllers` OU remains separate.

## 6. Department Security Groups

Four Global Security Groups were created and verified through PowerShell:

| Security group | Department |
| :--- | :--- |
| `GG_HR` | Human Resources |
| `GG_IT` | Information Technology |
| `GG_Finance` | Finance |
| `GG_Management` | Management |

## 7. Employee Accounts

Created four fictional employee accounts, confirmed they were enabled, and verified their group memberships:

| Employee | Username | Department | Security group |
| :--- | :--- | :--- | :--- |
| Olivia Reyes | `oreyes` | HR | `GG_HR` |
| Ethan Cruz | `ecruz` | IT | `GG_IT` |
| Felix Santos | `fsantos` | Finance | `GG_Finance` |
| Mia Garcia | `mgarcia` | Management | `GG_Management` |

> **Important:** Employee passwords and the DSRM recovery password should be kept private and stored securely.

## 8. Useful PowerShell Verification Commands

**Check domain information:**
```powershell
Get-ADDomain | Format-List DNSRoot,NetBIOSName,DomainMode
```

**Check essential services:**
```powershell
Get-Service NTDS,DNS,Netlogon,KDC
```

**Check DNS zones:**
```powershell
Get-DnsServerZone | Format-Table ZoneName,ZoneType,IsDsIntegrated,ReplicationScope -AutoSize
```

**Check Domain Controller discovery:**
```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.hushandhashed.internal 192.168.56.10
```

**View employee accounts:**
```powershell
Get-ADUser -Filter * -SearchBase "OU=Departments,OU=HushAndHashed,DC=hushandhashed,DC=internal" -Properties Department |
Format-Table Name,SamAccountName,Department,Enabled -AutoSize
```

**View department group membership:**
```powershell
Get-ADGroup -Filter * -SearchBase "OU=Groups,OU=HushAndHashed,DC=hushandhashed,DC=internal"
```

## 9. Current Project Status

| Task | Status |
| :--- | :--- |
| Install Windows Server 2025 | Completed |
| Configure VirtualBox networking | Completed |
| Assign static Host-only IP | Completed |
| Install AD DS role | Completed |
| Create new Active Directory forest | Completed |
| Configure DNS | Completed and verified |
| Verify Domain Controller services | Completed |
| Create company OUs | Completed |
| Create department security groups | Completed |
| Create employee accounts | Completed |
| Verify employee group membership | Completed |