Overall, this lab was pretty straightforward as most of the commands were simple to follow and stemmed off of each other meaning you only really had to change small parts of the code for some of the deliverables. I had to use a weird way to install remmina, as a basic sudo snap install remmina kept giving me an error saying there was no file location. However, by using apt-get install remmina I was able to get around the problem and install remmina. 

In order to enable Remote Desktop in Powershell you must run the following two commands:
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0,
Enable-NetFirewallRule -DisplayGroup "Remote Desktop".

To enable High performance Mode, you must run the following two commands: 
powercfg -list,
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c

Sudo nmap 10.0.17.173 -p 3389, or -A, or -sV.

For scanning only open ports using nmap, use this code:
sudo nmap 10.0.17.173 -sV -p 1-6000

You can also list individuals ports as long as there is a comma in between, like so:
sudo nmap 10.0.17.173 -p 335,432,543543, etc..

