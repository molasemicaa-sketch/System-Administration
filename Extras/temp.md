## open active directory
   ```powershell
   gpmc.msc
   ```

## check if the admin is locked out in DC01
   ```powershell
  Get-ADUser Administrator -Properties Enabled,LockedOut,PasswordLastSet |
  Format-List Name,Enabled,LockedOut,PasswordLastSet
   ```
  ```text
  Expected output:
    Enabled          : True
   LockedOut        : False
   ```
## if admin credentials rejected
  ```powershell
   Get-ADUser Administrator -Properties Enabled,LockedOut,PasswordLastSet |
   Format-List Name,Enabled,LockedOut,PasswordLastSet
   ```
## switch to admin inside a user's account in cmd 
   ```cmd
   runas /user:HUSHANDHASHED\Administrator cmd.exe
   ```
