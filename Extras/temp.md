## check if the admin is locked out in DC01
   ```powershell
  Get-ADUser Administrator -Properties Enabled,LockedOut,PasswordLastSet |
  Format-List Name,Enabled,LockedOut,PasswordLastSet
   ```
