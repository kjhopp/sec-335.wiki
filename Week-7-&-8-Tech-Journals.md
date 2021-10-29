# Lab 7.1 Exploiting pippin.shire.local
## Active Recon and Service Enumeration
### Finding Address of the Domain
> ![image](https://user-images.githubusercontent.com/56058382/138491579-b0ff4fe2-189c-4d9c-81fa-e280e73c2ede.png)
### Open Ports, Services and Version
> ![image](https://user-images.githubusercontent.com/56058382/138491797-a3449af0-ddac-45ea-8d44-1fe558d2e59d.png)
> ![image](https://user-images.githubusercontent.com/56058382/138491851-380752bd-7d87-48e6-b47c-8f372e266482.png)
> ![image](https://user-images.githubusercontent.com/56058382/138491883-16a1a064-7aed-4c55-9e4d-c263a395ab45.png)
> ![image](https://user-images.githubusercontent.com/56058382/138491921-1a92faa8-111e-4067-aabb-4bf61e99b485.png)
* **ftp**: version vsftpd 3.0.2 (2012)
* **ssh**: version OpenSSH 7.4 (2016)
* **http**: version Apache httpd 2.4.6 (2013)
* Client Application (Web Browser):
> ![image](https://user-images.githubusercontent.com/56058382/139465773-cb1fba4e-01ed-4aa5-ae47-c92b614b64d6.png)
* We haven’t worked with port 21 and when I looked at the versions of ssh, http and the ftp services, and the /21 has not been updated the longest:
> ![image](https://user-images.githubusercontent.com/56058382/139466026-f34d571d-926f-4276-a7cd-03526a0da69b.png)
> ![image](https://user-images.githubusercontent.com/56058382/139466096-fbcc5bdc-8141-4f3c-b250-84276a2c5b1e.png)

## Remote Code Execution
* Create files on the remote host on pippin.shire.local (one of the services was configured poorly)
* Upload a test file:
* List of scripts on NMap
> ![image](https://user-images.githubusercontent.com/56058382/139466436-821db927-8eb2-4712-bfbc-b84f4434a516.png)
* NMap command that allows for ftp connection on port 21 ^^**might not be right**^^
> ![image](https://user-images.githubusercontent.com/56058382/139466515-fa0469ad-017b-4223-b9db-8aa7aea8606b.png)
> ![image](https://user-images.githubusercontent.com/56058382/139467055-d26efc0e-2d9f-4bc2-99be-914ea1dc5fe6.png)
* FTP connection on 10.0.5.25 (pippin)
> ![image](https://user-images.githubusercontent.com/56058382/139467162-09a58205-f9f8-4fa3-9508-3369b8655647.png)
* Transfer the LocalSettings.php file to Kali machine:
> ![image](https://user-images.githubusercontent.com/56058382/139467335-cdd641f5-60c9-4c12-8540-c5e737e9283b.png)
* Then upload ollie.php (which was just a small test file that I have on the Kali machine) in the /upload directory with the following command:
> ![image](https://user-images.githubusercontent.com/56058382/139467709-2af0d1be-73cc-43ed-82b6-17e6192c39f6.png)
* The following should be seen:
> ![image](https://user-images.githubusercontent.com/56058382/139468056-1e5e4e38-34e3-4412-86c9-6ec0eb0d0336.png)


##

## Reflection
 

# Floating Lab - Penetration Testing