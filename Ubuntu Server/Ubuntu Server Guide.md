# CREATING AN UBUNTU SERVER
1.	Make sure that Virtualization is enabled; press ctrl+shift+esc to Open Task Manager, go to performance and check virtualization
2.	Download Virtual Box from VirtualBox.Org. Check your OS version and Install.
3.	Download Ubuntu ISO Server from https://ubuntu.com/download/server

# VIRTUAL MACHINE REQUIREMENTS
|Configuration             | Setting                |
|--------------------------|------------------------|
|RAM                       | 4096 MB                |
|CPU                       | 2 cores                |
|Disk                      | 30 GB                  |
|Disk format               | VDI                    |
|Allocation                | Dynamically Allocated(leave blank if option not available)  |
|Network                   | NAT                    |
## Before creating the VM, organize where VirtualBox stores your virtual machines.
•	Open VirtualBox.
•	Click File.
•	Select Preferences (or Settings, depending on version).
•	Find Default Machine Folder under General.
•	Set it to preffered location

# CREATING A VIRTUAL MACHINE
Skip this step if you already know how to do this

## 1. Click New (Blue icon which looks like a sun)
Enter the following
|Field	|Value |
|-------|---------|
|Name |	UBUNTU-SERVER-01|
|ISO Image	| Select your Ubuntu Server ISO|
|Type	| Linux  |
|Version	|Ubuntu (64-bit)|
If you see an option called Unattended Installation, you can disable it for this first installation in-order to manually configure evrything.
## 2. Configure RAM and CPU by setting it to  4096 MB and 2 cores respectively.

## 3. Create a virtual hard disk (30 GB)

## 4. Make sure the adapter is NAT by checking Network Settings on VM manager

# SET UP VIRTUAL MACHINE

## 1. Start the VM and wait for the countdown to finish

## 2. After countdown, installation will begin wait for it to finish

## 3. Select Language, English Preferrably

## 4. Let screen stay in archive mirror for like 3 minutes and click on continue


## 5. Select ‘Use an Entire Disk’ and ‘Set up this disk as an LVM group’. If you see OpenSSH Server, check that option

## 6. Fill out the profile configuration form, make sure your servers name is ‘UBUNTU-SEVER-01’

## 7. Select Install OpenSSH server

## 8. If you see "Please remove the insatllation medium, then press ENTER:"
     EJECT THE ISO FILE! Shut down VM first, open VM manager, select UBUNTU-SERVER-01, Click Settings, Select Storage, Under IDE controller, select the UBUNTU ISO, click the small CD icon and remove. If you don’t see ISO there, it auto ejected and that’s okay.

### go to storage > Controller: IDE > Right click Disk icon containing your ISO file> Remove 

## 9.Run machine again and it shall bring you to log-in screen, enter credentials. YOU MUST SEE A SUCCESS SCREEN

## 10. Update Configuarations
Enter the following:
|COMMANDS|Purpose|
|-----------|------------|
|sudo apt update |update packages||sudo apt upgrade |upgrade packages|
|lsb_release -a    |Check your linux version|
|ip addr |check internet connection, look for ‘enp0s3’, and ip address, something like ‘10.0.2.15’.|
|ping -c 4 google.com |check if internet works|

Download the .docx guide <a href="https://drive.google.com/drive/folders/1awBPssiAnnah1ZTO_9xbZDXFaXkG6hIN?usp=sharing"> here </a>







