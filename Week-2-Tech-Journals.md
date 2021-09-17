# Host Discovery
* `ping [IP address] -c 1` -- sends only one packet on the ping
* one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50 and should have an output of a list of "up IP addresses" into a sweep.txt file: `nmap -sP 10.0.5.2-50 > sweeptxt`
* ![image](https://user-images.githubusercontent.com/56058382/133714842-fda6f62a-6bd9-4a5b-ae48-e2399b0e49e1.png)
* `for i in {2..50}; do ping -c 1 10.0.5.$i | grep 'from'; done > sweep.txt`-- same thing with fping
* I noticed that there was only one ICMP packet in the results of deliverable 5 than in the ping and fping tests. There also were no TCP packets in the fping and ping Wireshark results.
* Results from nmap -sn scan as an unprivileged user:
* ![image](https://user-images.githubusercontent.com/56058382/133715968-6011653b-30d3-47eb-9549-9f2bea688653.png)
* Results from nmap -sn scan as a sudo user:
* ![image](https://user-images.githubusercontent.com/56058382/133716144-7867c3b3-ada3-40f5-a056-49ce09fc2185.png)
* NMap scans differ from when being an unprivileged user and a privileged user -- you will get more information in sudo
* nmap -sn scan of the IP addresses 10.0.5.20-50 into a sweep.txt file:
* ![image](https://user-images.githubusercontent.com/56058382/133716380-391f0001-e475-4f91-a825-8d30eb5f647d.png)

## Reflection
> This lab was a class activity, but since I was away from class that day I had to do this myself, which wasn't too bad, but I do think it would have helped to have someone else's view on it. It took a bit for me to remember how to use NMap scans as it has been a little while since I have worked on them. I realized quickly that it wasn't too bad and it helped to keep a few sticky notes around me with what each type of scan did and what the IP addresses I was working with were. I also had to remember that my syntax was very important and that I need to triple check everything before I do it. Another thing that I learned is that the NMap official website is the best resource when working with NMap.

# Port Scanning 1 
## With bash - single host single port
* Wireshark scan on wg0 that filters tcp port 80 
* Start scan and execute the command: `bash -c "echo >/dev/tcp/10.0.5.20/80"`
* Should get a result like this:
* ![image](https://user-images.githubusercontent.com/56058382/133823838-f0f3ddc1-6c43-4e52-ab71-4370c5aa985b.png)

## Multi host and multi port
* Add onto the last example by creating a list of targets, list of popular tcp ports and recreate this script buyt add some enhancements like error checking, parameter and option checking and output enhancements:
* ![image](https://user-images.githubusercontent.com/56058382/133823768-819345f6-48a1-4d8e-b051-128b03efbed5.png)
* CONTINUE LATER
* The target was the file /dev/tcp/thehostip/tcpport -- I found the /dev directory in Kali, but I was unable to find the tcp/thehostip/thetcpport. I found online that the /dev directory has entries for physical devices that may be present on the network or not be present on the network. I am assuming that this is just a temporary file created for a specific purpose. The /dev/tcp/thehostip/thetcpport will open a tcp connection to the specific host and specific port. 

## NMap

##NMap Default Scan
* run wireshark on wg0
* output of the sudo nmap 10.0.5.22:
* ![image](https://user-images.githubusercontent.com/56058382/133824377-6eec0e7d-4c9b-4c6b-a6dc-899362533386.png)


## Reflection
>  This lab was difficult for the second deliverable, but the rest were very simple and straightforward. The second deliverable consisted of creating a list of targets, list of popular TCP ports, and then adding enhancements like error checking, parameter, and option checking and output enhancements. It was difficult to find sources online that did not overcomplicate the process of error checking and handling and could not get it done initially but after a while we figured it out. I found that it was easier to go back to it and then move on and get the other deliverables done first so I could come back with a fresh mind to the problem. 

# Port Scanning 2 
## NMap Flags and Techniques
* `nmap -p 3389 [IP address of target]` -- this is an NMap scan against the RDP port
* `nmap -sV 3389 [IP address of target]` -- gives a more detailed report than just NMap port scan version detection
* `nmap -A 3389 [IP address of target]` -- more info on the host and expose service
* `nmap -p 1-6000 [IP address of target]` -- scan a range of ports
* `nmap 10.0.17.111 -p 135,139,445,3389,5040,5357 -sV` -- version scan against specific ports
* `nmap 10.0.17.111 -p 135,139,445,3389,5040,5357 -A` -- OS Detection, Version Detection, Script Scanning and traceroute to your target

## How to set up RDP via Powershell
* `Enter-PSSession -ComputerName server.domain.local -Credential domainadministrator`-- to connect to the server remotely
* `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0` -- change resigtry parameter fDenyTSConnections 1-10 on the remote computer
* `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` -- allow incoming RDP connection in the Windows Firewall

## How to Install Remmina
* `echo 'deb http://ftp.debian.org/debian stretch-backports main' | sudo tee --append /etc/apt/sources.list.d/stretch-backports.list >> /dev/null`
* `sudo apt update`
* `sudo apt install -t stretch-backports remmina remmina-plugin-rdp remmina-plugin-secret remmina-plugin-spice`

## Reflection
> One of the struggles that I had doing this lab was getting the syntax of the nmap especially with the flags and where they fall in each command, but that was a simple learn with some google search and some look back at my old notes from freshman year. I also had to remind myself how to set up RDP via Powershell on the Windows 10 machine and I ran into a problem where it wasn't working. I found out that I had not allowed for RDP connection through the Windows Firewall which is important to RDP connection. I thought this lab was a good refresher on my past NMap knowledge and reminded me of some small nuisances that I will need to remember throughout the rest of the course. 


