## Exploiting Cupcake

### Passive Recon
* The target is running a webserver that has a running status

### Active Recon
* Target: 10.0.5.23 cupcake.shire.local
* Run a basic nmap scan to see what ports are open -- ports 22 and 80 are
* Version Detection Scan:
* ![image](https://user-images.githubusercontent.com/56058382/134705169-b8ac3225-f5d1-4389-a0dc-7bbc06102f33.png)'
* ![image](https://user-images.githubusercontent.com/56058382/134705438-3316035b-35bd-437f-af79-277c8bd1d3cd.png)
* Apache 2.2.15
* OpenSSH 5.3
* Operating System: CentOS 6 
* Release: 03/06/2010 
* How it was found: vault.centos.org - /os /x86_64 /packages
* ![image](https://user-images.githubusercontent.com/56058382/135555410-122ee42f-3c1f-4c8d-bd18-1142413ebbc2.png)

### Dealing with Targets and Scans
* Install nmaptocsv using: `sudo apt install python3-pip` `sudo pip install nmaptocsv`
* Organize scans into a google sheet -- FINISH

### Vulnerability Detection
* Remote vulnerabilities found:
* Visited 10.0.5.23, Bash script and CGI, ShellShock Exploit
* \

###Testing the Vulnerability


## Reflection on Class Lab
