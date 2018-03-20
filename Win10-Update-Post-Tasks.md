Did this after Win10 1709 (OS Build 16299.309) Install

### Group Policy Edits
Disable Windows Defender realtime scanner

`gpedit.msc` starts group policy editor

Computer Configuration\Administrative Templates\Windows Components\Windows Defender Antivirus

Turn off windows Defender Antivirus <- Don't need it, don't do risky stuff, then no point

### Remove MS App I don't use
In Powershell admin mode

To See apps that might need stripping

`Get-AppxPackage | Select Name, PackageFullName`

I deleted the following...

`Get-AppxPackage *Microsoft.GetHelp* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.MicrosoftStickyNotes* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.XboxApp* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.Messaging* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.FlightDashboard* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.WindowsCalculator* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *BookviserInc.BookviserReader* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.Microsoft3DViewer* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.Avatars* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.XboxSpeechToTextOverlay* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.MSPaint* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.Wallet* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.OneConnect* -AllUsers | Remove-AppxPackage`

`Get-AppxPackage *Microsoft.Print3D* -AllUsers | Remove-AppxPackage`


### Disable Error Reporting
Open regedit.exe navigate to:

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting`

Find the value named "Disabled" or add a new DWORD value with this name if it doesn't exist. The default value of this key is 0. Double click it to edit, change the value to 1 and save.

This will now reflect in the "Security and Maintenance Screen" where "Report Problems" is now set to "off"
![Disable Error Reporting](https://raw.githubusercontent.com/defender-red/win10/master/images/Win10-Error-Reporting-Off.gif)

### Advance Option Settings in Windows Update
Updating computers when updates are available has never been a good idea. So let the others do their updates and when there is sufficient time elapse then they are safer to install.

Choose when updates are installed -> Semi-Annual Channel (Deferred install, safer)

Defer updates to maximum (Set to 8 currently)

Pause Updates On (Delays updates even further)
### Other Settings
Settings -> System -> Multitasking -> Turn snap off

Settings -> System -> Power & Sleep (10 minutes is way to low for screen save)

Settings -> System -> Projecting to TV -> Turn off, don't need an attack vector

Settings -> System -> Shared Experience -> Turn off

Settings -> System -> Remote Desktop -> Turn off

Settings -> Devices -> Autoplay -> Set it all off

Settings -> Network & Internet -> Wi-Fi -> Turn off paid plans, recommended, hotspots

Settings -> Personalization -> Taskbar -> Select icons that appear on taskbar -> disable irrelevant ones

Settings -> Cortana -> Set it all off

Setting -> Privacy -> Set it all off

Setting -> Account -> Your Info -> Disable Login

Settings -> Ease of Access -> Keyboard -> Disable Sticky Keys

### Power Option
On the MacPro this option causes the computer to have to be booted twice to start. The first boot fails because its trying to do a fast boot, then on second reboot it goes into normal boot. So this option cause computer to always go into normal boot.

Control Panel\All Control Panel Items\Power Options\Choose what the power buttons do

Turn off fast startup


