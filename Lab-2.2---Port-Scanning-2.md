In order to enable Remote Desktop in Powershell you must run the following two commands:
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0,
Enable-NetFirewallRule -DisplayGroup "Remote Desktop".

To enable High performance Mode, you must run the following two commands: 
powercfg -list,
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c

