# Connecting CLIENT01 to Company Network

## Introduction
The purpose of this activity is to configure a Windows client virtual machine (`CLIENT01`) and integrate it into an Active Directory domain environment managed by a Domain Controller (`DC01`). By completing these steps, you will establish static IP addressing, configure proper DNS resolution pointing to the Domain Controller, verify network and directory service connectivity, and securely join the client machine to the `hushandhashed.internal` domain for centralized management and authentication.

---

## Prerequisites
* Ensure both the **CLIENT01** and **DC01** virtual machines are powered on.

---

## 1. Verify Your Windows 11 Installation
Confirm that Windows has the correct edition installed before proceeding with network configuration.

On **CLIENT01**:
1. Right-click the **Start** button.
2. Select **Terminal (Admin)** or **Windows PowerShell (Admin)**.
3. Run the following commands to inspect the OS details and network adapters:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName,WindowsVersion,OsBuildNumber
Get-NetAdapter | Format-Table Name,Status,InterfaceDescription -AutoSize
Get-NetIPConfiguration
```

---

## 2. Review Current Configuration
Run the following command to verify the exact Windows edition:

```powershell
DISM /Online /Get-CurrentEdition
```

**Expected Output:**
```text
Current Edition : Professional
```
*This confirms that the installed edition is Pro, which is required for joining an Active Directory domain.*

---

## 3. Configure CLIENT01's Host-Only IP Address
Assign a static IP address to the host-only network adapter (`Ethernet 2`) so it can reliably communicate with the Domain Controller.

1. **Disable DHCP on Ethernet 2:**
   ```powershell
   Set-NetIPInterface -InterfaceAlias "Ethernet 2" -AddressFamily IPv4 -Dhcp Disabled
   ```

2. **Remove the old DHCP IP address:**
   ```powershell
   Get-NetIPAddress -InterfaceAlias "Ethernet 2" -AddressFamily IPv4 |
   Where-Object {$_.IPAddress -eq "192.168.56.103"} |
   Remove-NetIPAddress -Confirm:$false
   ```

3. **Assign the new static IP address:**
   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress "192.168.56.20" -PrefixLength 24
   ```

---

## 4. Configure DNS
The Domain Controller (`DC01`) provides DNS services at `192.168.56.10`. Configure both adapters to use this DNS server so Windows consistently resolves Active Directory records, and ensure only the host-only adapter registers its IP address in DNS.

1. **Set Host-Only DNS (`Ethernet 2`):**
   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses "192.168.56.10"
   ```

2. **Set NAT DNS (`Ethernet`):**
   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "192.168.56.10"
   ```

3. **Configure DNS registration settings:**
   ```powershell
   Set-DnsClient -InterfaceAlias "Ethernet" -RegisterThisConnectionsAddress $false
   Set-DnsClient -InterfaceAlias "Ethernet 2" -RegisterThisConnectionsAddress $true
   ```

4. **Verify your updated network configuration:**
   ```powershell
   Get-NetIPConfiguration
   ```

---

## 5. Run DC01 and Test Communication
Ensure `DC01` is running, then run the following diagnostic checks from the `CLIENT01` administrator terminal.

1. **Test basic connectivity to DC01:**
   ```powershell
   ping 192.168.56.10
   ```

2. **Test domain DNS resolution:**
   ```powershell
   nslookup hushandhashed.internal 192.168.56.10
   ```

3. **Test Active Directory service discovery:**
   ```powershell
   nslookup -type=SRV _ldap._tcp.dc._msdcs.hushandhashed.internal 192.168.56.10
   ```

4. **Verify network configuration and hostname:**
   ```powershell
   Get-NetIPConfiguration
   hostname
   ```

5. **Test LDAP connectivity:**
   *(LDAP—Lightweight Directory Access Protocol—is a standard communication protocol that lets software applications quickly look up and verify information stored in a centralized network directory.)*
   ```powershell
   Test-NetConnection 192.168.56.10 -Port 389
   ```

6. **Verify computer name:**
   ```powershell
   $env:COMPUTERNAME
   ```

7. **Verify Static IP Address state:**
   ```powershell
   Get-NetIPAddress -InterfaceAlias "Ethernet 2" -AddressFamily IPv4 |
   Format-Table IPAddress,PrefixLength,AddressState -AutoSize
   ```
   **Expected Output:**
   ```text
   IPAddress       PrefixLength AddressState
   ---------       ------------ ------------
   192.168.56.20   24           Preferred
   ```

8. **Check DNS servers on all adapters:**
   ```powershell
   Get-DnsClientServerAddress |
   Format-Table InterfaceAlias,AddressFamily,ServerAddresses -AutoSize
   ```
   **Expected Output:**
   ```text
   InterfaceAlias              AddressFamily ServerAddresses
   --------------              ------------- ---------------
   Ethernet                                2 {192.168.56.10}
   Ethernet                               23 {fd17:625c:f037:2::3}
   Ethernet 2                              2 {192.168.56.10}
   Ethernet 2                             23 {}
   Loopback Pseudo-Interface 1             2 {}
   Loopback Pseudo-Interface 1            23 {fec0:0:0:ffff::1, fec0:0:0:ffff::2, fec0:0:0:ffff::3}
   ```

9. **Confirm computer name is `CLIENT01`:**
   ```powershell
   $env:COMPUTERNAME
   ```
   **Expected Output:**
   ```text
   CLIENT01
   ```

---

## 6. Verify Domain Resolution Before Joining
Confirm that Windows is actively resolving your company domain through `DC01`.

1. **Test standard DNS resolution for the domain:**
   ```powershell
   Resolve-DnsName hushandhashed.internal
   ```
   **Expected Output:**
   ```text
   Name                                           Type   TTL   Section    IPAddress
   ----                                           ----   ---   -------    ---------
   hushandhashed.internal                         A      600   Answer     192.168.56.10
   ```

2. **Test DNS resolution for the Domain Controller:**
   ```powershell
   Resolve-DnsName dc01.hushandhashed.internal
   ```
   **Expected Output:**
   ```text
   Name                                           Type   TTL   Section    IPAddress
   ----                                           ----   ---   -------    ---------
   dc01.hushandhashed.internal                    A      3600  Answer     192.168.56.10
   ```

3. **Verify Domain Controller locator service:**
   ```powershell
   nltest /dsgetdc:hushandhashed.internal /force
   ```
   **Expected Output:**
   ```text
              DC: \\DC01.hushandhashed.internal
         Address: \\192.168.56.10
        Dom Guid: e0e0ba74-446c-4b09-995d-b00cee520aa6
        Dom Name: hushandhashed.internal
     Forest Name: hushandhashed.internal
    Dc Site Name: Default-First-Site-Name
   Our Site Name: Default-First-Site-Name
           Flags: PDC GC DS LDAP KDC TIMESERV GTIMESERV WRITABLE DNS_DC DNS_DOMAIN DNS_FOREST CLOSE_SITE FULL_SECRET WS DS_8 DS_9 DS_10 KEYLIST DS_13
   The command completed successfully
   ```

---

## 7. Join CLIENT01 to the Domain
Make sure `DC01` is powered on before executing the domain join commands.

1. **Store domain administrator credentials:**
   ```powershell
   $credential = Get-Credential
   ```
   *(Enter the domain administrator username and password when prompted.)*

2. **Execute the domain join and restart:**
   ```powershell
   Add-Computer -DomainName "hushandhashed.internal" -Credential $credential -OUPath "OU=Computers,OU=HushAndHashed,DC=hushandhashed,DC=internal" -Restart
   ```
   *The computer will automatically restart to apply the domain membership changes.*