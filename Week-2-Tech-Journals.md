# Activity 2.1 - Host Discovery
## Technical

## Non-Technical

# Lab 2.2 - Port Scanning 

## NMap Flags and Techniques
* `nmap -p [3389] [IP address of target]` -- this is an nmap scan against the RDP port
* 

## How to set up RDP via Powershell
* `Enter-PSSession -ComputerName server.domain.local -Credential domainadministrator`-- to connect to the server remotely
* `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0` -- change resigtry parameter fDenyTSConnections 1-10 on the remote computer
* `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` -- allow incoming RDP connection in the Widnows Firewall


