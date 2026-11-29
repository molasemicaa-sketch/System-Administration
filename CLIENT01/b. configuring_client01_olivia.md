# Configuring CLIENT01 Olivia

## Verify Olivia’s Domain Session

On `CLIENT01`, log in as Olivia, then follow these steps:

1. Press **Windows + R**.
2. Type `powershell.exe` and press **Enter**.
3. Run the following commands to verify the user and domain status:

```powershell
whoami
```

```powershell
Get-CimInstance Win32_ComputerSystem | Format-List Name,Domain,PartOfDomain
```

4. Check whether Olivia's HR security group is recognized by her Windows session:

```powershell
whoami /groups | findstr /i "GG_HR"
```

### Verification Output

```text
PS C:\Users\oreyes> whoami
hushandhashed\oreyes

PS C:\Users\oreyes> Get-CimInstance Win32_ComputerSystem |
>> Format-List Name,Domain,PartOfDomain

Name         : CLIENT01
Domain       : hushandhashed.internal
PartOfDomain : True

PS C:\Users\oreyes> whoami /groups | findstr /i "GG_HR"
HUSHANDHASHED\GG_HR                           Group            S-1-5-21-3205606639-3031448841-995862722-1101 Mandatory group, Enabled by default, Enabled group
```