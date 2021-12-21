# Home
`windows-proxy-management` works based on `netsh.exe`.  
**Administrator rights** are required to apply data to Windows.

## Shortcut
|Condition|Key|Action|
|---|---|---|
||Control+S|Save current data|
||Insert(INS)|New Proxy|
|Item Select|Delete(DEL)|Remove this proxy|
|Item Select|Control+E|Modify this proxy|
|Item Multi Select|Control+E|Modify this **type**|
||Control+A|Select All|
|Item Select|Space bar|Toggle active|

## Manual
proxy data = Data managed by this tool  
Main list item = Current proxy data  

### List
Active = Data added upon activation
When the type is set to `WSL2`, the `IP automation` function is used.

### Button
Current Status = Get the current proxy state
Apply = Save & Apply current settings.

### Menu
File->Reload = Cancels the current setting and recalls the setting data.  
File->Restore = Load the saved file with Save as.  
File->Save = Save the current settings.  
File->Save as = Save the current settings as.  
Tool->Proxy Reset = Reset applied proxy settings.  
Tool->WSL = If the type is WSL2, the IP is automatically changed to WSL IP.  



