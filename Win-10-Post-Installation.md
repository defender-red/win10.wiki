This is what I did 2016 so some might no longer be relevant.

### Windows 10 Pro (see Activation tab in (Settings -> Update & Security))
    disable Cortana large realestate on task bar
    rightclick on long textbar, from Search-> No Icon
    set default browser to chrome (setting in chrome win10 will reset it back to edge)
    check for windows updates, in advanced, notify to schedule updates,	defer updates

disable via firewall
 	windows Problem Reporting
 	C:\windows\system32\wermgr.exe

### Power Option
On the MacPro this option causes the computer to have to be booted twice to start. The first boot fails because its trying to do a fast boot, then on second reboot it goes into normal boot. So this option cause computer to always go into normal boot.

Control Panel\All Control Panel Items\Power Options\Choose what the power buttons do

Turn off fast startup

### Performance Options (Visual Effects)
	Adjust for best performnce and then select only Smooth Edges of Screen Fonts

Settings -> Personalization -> Colors (Make Startbar transparent...) Off
Settings -> Personalization -> Start -> Show Suggestions off
Settings -> Personalization -> Start -> Choose which folder appears on start

Disk Cleanup (App will allow old windows to be deleted)
	Previous Windows Installations
	RetailDemo Offline content

Services to Disable
	Diagnostic Policy Service (When has their diagnostics ever been usefull?)
   dmwappushsvc
   Connected User Experiences and Telemetry

Settings ->	Privacy
	Camera   (Disable Apps not using camera)
	Microphone  (Disable apps not using microphone)
	Background Apps (Disable all but Skype (Store full screen version) and Alarms & Clock)
*
#### Removes all the Metro Bullshit
    From Windows Power Shell (run as Admin)
	Get-AppXProvisionedPackage -online | Remove-AppxProvisionedPackage -online
	Get-AppXPackage | Remove-AppxPackage
    Get-AppxPackage -AllUsers | Remove-AppxPackage
*
Unpin all the tiles on Start Menu so that Tile section will not show (Skinnier Start Menu)

### Remove One Drive
	%SystemRoot%\SysWOW64\OneDriveSetup.exe /uninstall
	rd "%UserProfile%\OneDrive" /Q /S
	rd "%LocalAppData%\Microsoft\OneDrive" /Q /S
	rd "%ProgramData%\Microsoft OneDrive" /Q /S

### Other Options to change
    Set UAC to second lowest, if you set it to lowest Microsoft Edge will not start and snapshots cannot be created

    Create Restore Point for C: Drive (Enable via System Properties -> System Protection
    Note: If using Bootcamp there are two drivers appleHFS and appleMNT that need to be disabled via the autoruns (technet 
    download, google it) program

    Settings -> Update & Security -> Advanced Options -> Choose how updates are delivered -> Updates from more than one place (Off)

    Settings -> Privacy -> Speech,inking & typing -> Get to know me (Ensure its off)

    Settings -> Privacy -> Location (Turn all off)

### Disable Windows telementary
`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\DataCollection`

There you need to create a new a 32-bit DWORD value named AllowTelemetry and set it to 0

Also disable the following services

    Diagnostics Tracking Service

    dmwappushsvc

