## Exploiting Cupcake

## About the Lab
> In this class lab we walked through with our professor how to exploit and gain root access on cupcake.shire.local.

### Passive Recon
* The target is running a web server that has a running status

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
  * Visited 10.0.5.23
  * Bash script and CGI
  * ShellShock Exploit

### Testing the Vulnerability
* Target's running kernel version:
* ![image](https://user-images.githubusercontent.com/56058382/135560862-5d432b75-5b84-47e2-9dc4-a018c1bfb771.png)
* ![image](https://user-images.githubusercontent.com/56058382/135560884-f3fd879f-9166-47ae-83c6-8430b9956183.png)
* NMap that shows the contents of /etc/passwd:
* ![image](https://user-images.githubusercontent.com/56058382/135561579-34d3c061-af09-4c0c-8b59-9c7512d006e6.png)
* Curl that shows code behind the status CGI:
* ![image](https://user-images.githubusercontent.com/56058382/135561642-1e074818-a5b5-460f-8338-002e16168c27.png)
* Curl that shows the results of running ifconfig:
* ![image](https://user-images.githubusercontent.com/56058382/135561684-253ba4a6-995b-4493-ad4d-9b5becf60758.png)

### Building a password list
* Perform a case insensitive search for the search term on the contents of the file /usr/share/wordlists/rockyou.txt.gz
* ![image](https://user-images.githubusercontent.com/56058382/135562288-23eef423-ec36-4ce5-88af-d95f483a25e3.png)

### Brute Force

### Root Compromise

## Reflection on Class Lab
> This lab was in class and it was very helpful to walk through this all together and get to learn through doing instead of just listening to a lecture. It was a great way to introduce Active Recon and was very helpful in the next lab in week 5. 