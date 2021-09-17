# Activity 2.1 - Host Discovery
## Technical
* `ping [IP address] -c 1` -- sends only one packet on the ping
* one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50 and should have an output of a list fo "up IP addresses" into a sweep.txt file: `nmap -sP 10.0.5.2-50 > sweeptxt`
* 

## Non-Technical

# Lab 2.2 - Port Scanning 

## NMap Flags and Techniques
* `nmap -p 3389 [IP address of target]` -- this is an nmap scan against the RDP port
* `nmap -sV 3389 [IP address of target]` -- gives a more detailed report than just nmap port scan version detection
* `nmap -A 3389 [IP address of target]` -- more info on the host and expose service
* `nmap -p 1-6000 [IP address of target]` -- scan a range of ports
* `nmap 10.0.17.111 -p 135,139,445,3389,5040,5357 -sV` -- version scan against specific ports
* `nmap 10.0.17.111 -p 135,139,445,3389,5040,5357 -A` -- OS Detection, Version Detection, Script Scanning and traceroute to your target

## How to set up RDP via Powershell
* `Enter-PSSession -ComputerName server.domain.local -Credential domainadministrator`-- to connect to the server remotely
* `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0` -- change resigtry parameter fDenyTSConnections 1-10 on the remote computer
* `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` -- allow incoming RDP connection in the Widnows Firewall

## How to Install Remmina
* `echo 'deb http://ftp.debian.org/debian stretch-backports main' | sudo tee --append /etc/apt/sources.list.d/stretch-backports.list >> /dev/null`
* `sudo apt update`
* `sudo apt install -t stretch-backports remmina remmina-plugin-rdp remmina-plugin-secret remmina-plugin-spice`




