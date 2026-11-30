# Configuring Department Folders

This guide outlines the process for creating departmental shared folders on a Windows Server (`DC01`) and securing them using Active Directory groups (following the AGDLP principle) and NTFS permissions via PowerShell.

Before proceeding make sure that you performed <a href="CLIENT01/b. configuring_client01_olivia.md"> these configurations </a>

---

## Concepts & Access Strategy

### Understanding Permission Types
* **Share Permissions:** Control what users can do with files and folders over the network (e.g., reading, editing, creating, and deleting files).
* **NTFS Permissions:** Control what users can do with files and folders both locally and over the network, offering more granular security control.

### Access Approach
* **Department Employees:** `Modify` access to their respective departmental folder.
* **Domain Administrators:** `Full Control` over all folders.
* **Other Departments:** No access to folders outside their own department.

---

## Phase 1: Folder Creation

### Step 1: Create the Departmental Folders
Open PowerShell on **DC01** using your Domain Administrator account and run the following script to create the root share directory (`C:\Shares`) and the four departmental subdirectories:

```powershell
$shareRoot = "C:\Shares"
$departments = @(
    "HR",
    "IT",
    "Finance",
    "Management"
)

New-Item -Path $shareRoot -ItemType Directory -Force | Out-Null

foreach ($department in $departments) {
    $folderPath = Join-Path $shareRoot $department
    New-Item -Path $folderPath -ItemType Directory -Force | Out-Null
    Write-Host "Created folder: $folderPath" -ForegroundColor Green
}
```

### Step 2: Verify the Folders
Confirm that all directories were created properly:

```powershell
Get-ChildItem "C:\Shares" -Directory | Format-Table Name,FullName -AutoSize
```

**Expected Output:**
```text
Name        FullName
----        --------
HR          C:\Shares\HR
IT          C:\Shares\IT
Finance     C:\Shares\Finance
Management  C:\Shares\Management
```

---

## Phase 2: Active Directory Security Groups (AGDLP)

### Step 3: Understand the AGDLP Method
To manage permissions professionally and scalably, we use **AGDLP**:
* **A** — **Accounts:** User accounts (e.g., Olivia Reyes / `oreyes`)
* **G** — **Global Groups:** Role/Department groups (e.g., `GG_HR`)
* **DL** — **Domain Local Groups:** Resource access groups (e.g., `DL_HR_Modify`)
* **P** — **Permissions:** Assigned directly to the Domain Local group (e.g., `Modify` permission on `C:\Shares\HR`)

*(Flow Example: `Olivia Reyes` $\rightarrow$ `GG_HR` $\rightarrow$ `DL_HR_Modify` $\rightarrow$ `Modify` access on `C:\Shares\HR`)*

### Step 4: Create Domain Local Security Groups
Run the following script on **DC01** to create the Domain Local groups and nest the existing Global groups inside them:

```powershell
$groupsOU = "OU=Groups,OU=HushAndHashed,$((Get-ADDomain).DistinguishedName)"
$departmentGroups = @(
    @{Name="DL_HR_Modify"; GlobalGroup="GG_HR"; Description="HR Folder Modify Access"},
    @{Name="DL_IT_Modify"; GlobalGroup="GG_IT"; Description="IT Folder Modify Access"},
    @{Name="DL_Finance_Modify"; GlobalGroup="GG_Finance"; Description="Finance Folder Modify Access"},
    @{Name="DL_Management_Modify"; GlobalGroup="GG_Management"; Description="Management Folder Modify Access"}
)

foreach ($group in $departmentGroups) {
    New-ADGroup `
        -Name $group.Name `
        -SamAccountName $group.Name `
        -GroupCategory Security `
        -GroupScope DomainLocal `
        -Path $groupsOU `
        -Description $group.Description

    Add-ADGroupMember `
        -Identity $group.Name `
        -Members $group.GlobalGroup

    Write-Host "Created $($group.Name) and added $($group.GlobalGroup)" -ForegroundColor Green
}
```

### Step 5: Verify the New Groups
Check that the Domain Local security groups exist in the target Organizational Unit (OU):

```powershell
Get-ADGroup -Filter * -SearchBase $groupsOU |
Select-Object Name,GroupScope,GroupCategory |
Format-Table -AutoSize
```

### Step 6: Verify Domain Local Group Membership
Verify that the Global Groups are nested inside the new Domain Local groups:

```powershell
$groups = @(
    "DL_HR_Modify",
    "DL_IT_Modify",
    "DL_Finance_Modify",
    "DL_Management_Modify"
)

foreach ($group in $groups) {
    Write-Host "`n$group MEMBERS:" -ForegroundColor Cyan
    Get-ADGroupMember -Identity $group |
    Format-Table Name,SamAccountName,ObjectClass -AutoSize
}
```

### Step 7: Verify End-to-End Group Hierarchy
Inspect both the Domain Local groups and the Global groups to verify user membership:

```powershell
$groupMap = @(
    @{DL="DL_HR_Modify"; GG="GG_HR"},
    @{DL="DL_IT_Modify"; GG="GG_IT"},
    @{DL="DL_Finance_Modify"; GG="GG_Finance"},
    @{DL="DL_Management_Modify"; GG="GG_Management"}
)

foreach ($item in $groupMap) {
    Write-Host "`n$($item.DL) contains:" -ForegroundColor Cyan
    Get-ADGroupMember -Identity $item.DL |
    Format-Table Name,SamAccountName,ObjectClass -AutoSize

    Write-Host "$($item.GG) contains:" -ForegroundColor Yellow
    Get-ADGroupMember -Identity $item.GG |
    Format-Table Name,SamAccountName,ObjectClass -AutoSize
}
```

**Expected Output:**
```text
DL_HR_Modify contains:
Name  SamAccountName ObjectClass
----  -------------- -----------
GG_HR GG_HR          group

GG_HR contains:
Name         SamAccountName ObjectClass
----         -------------- -----------
Olivia Reyes oreyes         user

DL_IT_Modify contains:
Name  SamAccountName ObjectClass
----  -------------- -----------
GG_IT GG_IT          group

GG_IT contains:
Name       SamAccountName ObjectClass
----       -------------- -----------
Ethan Cruz ecruz          user

DL_Finance_Modify contains:
Name       SamAccountName ObjectClass
----       -------------- -----------
GG_Finance GG_Finance     group

GG_Finance contains:
Name         SamAccountName ObjectClass
----         -------------- -----------
Felix Santos fsantos        user

DL_Management_Modify contains:
Name          SamAccountName ObjectClass
----          -------------- -----------
GG_Management GG_Management  group

GG_Management contains:
Name       SamAccountName ObjectClass
----       -------------- -----------
Mia Garcia mgarcia        user
```

---

## Phase 3: Configuring NTFS Permissions

### Step 8: Review Target & Existing Permissions
Our target permission matrix for the folders is as follows:

| Folder | Authorized Group | Permission |
| :--- | :--- | :--- |
| `C:\Shares\HR` | `DL_HR_Modify` | Modify |
| `C:\Shares\IT` | `DL_IT_Modify` | Modify |
| `C:\Shares\Finance` | `DL_Finance_Modify` | Modify |
| `C:\Shares\Management` | `DL_Management_Modify` | Modify |

We will also preserve administrative access for:
* `NT AUTHORITY\SYSTEM` — Full Control
* `BUILTIN\Administrators` — Full Control
* `HUSHANDHASHED\Domain Admins` — Full Control

Run the following script to inspect existing inherited permissions before making changes:

```powershell
$paths = @(
    "C:\Shares",
    "C:\Shares\HR",
    "C:\Shares\IT",
    "C:\Shares\Finance",
    "C:\Shares\Management"
)

foreach ($path in $paths) {
    Write-Host "`n========== $path ==========" -ForegroundColor Cyan
    (Get-Acl -LiteralPath $path).Access |
    Format-Table IdentityReference,
                 FileSystemRights,
                 AccessControlType,
                 IsInherited,
                 InheritanceFlags -AutoSize
}
```

### Step 9: Back Up Existing ACLs
Always back up Access Control Lists (ACLs) before modifying NTFS permissions:

```powershell
icacls "C:\Shares\*" /save "C:\Shares-acl-backup.txt" /T
Test-Path "C:\Shares-acl-backup.txt"
```

**Expected Output:**
```text
processed file: C:\Shares\Finance
processed file: C:\Shares\HR
processed file: C:\Shares\IT
processed file: C:\Shares\Management
Successfully processed 4 files; Failed processing 0 files
True
```

### Step 10: Configure HR Folder Permissions (Pilot)
Test the configuration on the HR folder first.

1. **Remove inherited permissions** (which removes default `BUILTIN\Users` access):
   ```powershell
   icacls "C:\Shares\HR" /inheritance:r
   ```

2. **Grant explicit permissions:**
   ```powershell
   icacls "C:\Shares\HR" /grant:r "NT AUTHORITY\SYSTEM:(OI)(CI)(F)" "BUILTIN\Administrators:(OI)(CI)(F)" "HUSHANDHASHED\Domain Admins:(OI)(CI)(F)" "HUSHANDHASHED\DL_HR_Modify:(OI)(CI)(M)"
   ```

> **Permission Flag Reference:**
> * `(OI)` — **Object Inherit:** Files inside the folder inherit these permissions.
> * `(CI)` — **Container Inherit:** Subfolders inside the folder inherit these permissions.
> * `(F)` — **Full Control**
> * `(M)` — **Modify**

**Resulting HR Access Control:**

| Account or Group | Permission |
| :--- | :--- |
| `NT AUTHORITY\SYSTEM` | Full Control |
| `BUILTIN\Administrators` | Full Control |
| `HUSHANDHASHED\Domain Admins` | Full Control |
| `HUSHANDHASHED\DL_HR_Modify` | Modify |
| *Other department groups* | *No access granted* |

### Step 11: Verify HR Permissions
Confirm the ACL on the HR folder:

```powershell
icacls "C:\Shares\HR"
```

**Expected Output:**
```text
C:\Shares\HR HUSHANDHASHED\DL_HR_Modify:(OI)(CI)(M)
             HUSHANDHASHED\Domain Admins:(OI)(CI)(F)
             BUILTIN\Administrators:(OI)(CI)(F)
             NT AUTHORITY\SYSTEM:(OI)(CI)(F)
Successfully processed 1 files; Failed processing 0 files
```

### Step 12: Configure Remaining Folders
Apply the same permission structure to the **IT**, **Finance**, and **Management** folders using a loop:

```powershell
$folderPermissions = @{
    "IT"         = "DL_IT_Modify"
    "Finance"    = "DL_Finance_Modify"
    "Management" = "DL_Management_Modify"
}

foreach ($entry in $folderPermissions.GetEnumerator()) {
    $path = "C:\Shares\$($entry.Key)"
    $group = "HUSHANDHASHED\$($entry.Value)"

    Write-Host "`nConfiguring $path..." -ForegroundColor Cyan

    icacls $path /inheritance:r
    if ($LASTEXITCODE -ne 0) {
        Write-Warning "Failed to remove inheritance on $path"
        continue
    }

    icacls $path /grant:r `
        "NT AUTHORITY\SYSTEM:(OI)(CI)(F)" `
        "BUILTIN\Administrators:(OI)(CI)(F)" `
        "HUSHANDHASHED\Domain Admins:(OI)(CI)(F)" `
        "${group}:(OI)(CI)(M)"

    if ($LASTEXITCODE -eq 0) {
        Write-Host "$path configured successfully!" -ForegroundColor Green
    }
    else {
        Write-Warning "Permission configuration failed on $path"
    }
}
```

### Step 13: Final Verification of All Folders
Verify that all four departmental folders have the exact required permissions:

```powershell
$folders = @("HR","IT","Finance","Management")

foreach ($folder in $folders) {
    Write-Host "`n========== $folder ==========" -ForegroundColor Cyan
    icacls "C:\Shares\$folder"
}
```

**Expected Output:**
```text
========== HR ==========
C:\Shares\HR HUSHANDHASHED\DL_HR_Modify:(OI)(CI)(M)
             HUSHANDHASHED\Domain Admins:(OI)(CI)(F)
             BUILTIN\Administrators:(OI)(CI)(F)
             NT AUTHORITY\SYSTEM:(OI)(CI)(F)
Successfully processed 1 files; Failed processing 0 files

========== IT ==========
C:\Shares\IT HUSHANDHASHED\DL_IT_Modify:(OI)(CI)(M)
             HUSHANDHASHED\Domain Admins:(OI)(CI)(F)
             BUILTIN\Administrators:(OI)(CI)(F)
             NT AUTHORITY\SYSTEM:(OI)(CI)(F)
Successfully processed 1 files; Failed processing 0 files

========== Finance ==========
C:\Shares\Finance HUSHANDHASHED\DL_Finance_Modify:(OI)(CI)(M)
                  HUSHANDHASHED\Domain Admins:(OI)(CI)(F)
                  BUILTIN\Administrators:(OI)(CI)(F)
                  NT AUTHORITY\SYSTEM:(OI)(CI)(F)
Successfully processed 1 files; Failed processing 0 files

========== Management ==========
C:\Shares\Management HUSHANDHASHED\DL_Management_Modify:(OI)(CI)(M)
                     HUSHANDHASHED\Domain Admins:(OI)(CI)(F)
                     BUILTIN\Administrators:(OI)(CI)(F)
                     NT AUTHORITY\SYSTEM:(OI)(CI)(F)
Successfully processed 1 files; Failed processing 0 files
```
