### Disable Error Reporting
Open Regedit. Navigate to:

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting

Find the value named "Disabled" or add a new DWORD value with this name if it doesn't exist. The default value of this key is 0. Double click it to edit, change the value to 1 and save.

This will now reflect in the 

![https://raw.githubusercontent.com/defender-red/win10/master/images/Win10-Error-Reporting-Off.gif](Disable Error Reporting)