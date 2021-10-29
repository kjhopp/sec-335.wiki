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
### Test File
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

## Output of /etc/passwd contents
* Found it is a php server because it is on index.php
* Now I can upload code to the webroot it is going to execute
* Rename the simple-backdoor.php file to ollie.php (or any other name)
> ![image](https://user-images.githubusercontent.com/56058382/139468516-dd504287-7058-4026-b853-d41b560355b6.png)
* Contents of the ollie.php file should look like this:
> ![image](https://user-images.githubusercontent.com/56058382/139468597-1a3decd6-9a76-4d51-9e05-230e2f6d23c9.png)
* Through FTP, upload the ollie.php file in the /upload directory with the `put ollie.php` command
* Then on the webshell if you use the following URL, you can see the contents of /etc/passwd by using `cat /etc/passwd`
> ![image](https://user-images.githubusercontent.com/56058382/139468874-0f0966a5-d86a-43f4-babe-7d1cb88722ac.png)
* Through this file I found the hostname of one of the users on the pippin.local.shire network: **peregrin.took**

## Loot
* Leveraging a misconfigured service there is some sensitive data within the MariaDB Service
* First find the /var/www/html/LocalSettings.php using a curl command and pipe into a new file on the Kali local machine:
> ![image](https://user-images.githubusercontent.com/56058382/139469878-5eee11df-e43e-4906-b76a-fb4378bc5e5e.png)
* The contents of that piped file should look like this:
> ![image](https://user-images.githubusercontent.com/56058382/139470040-c737a56d-a8eb-478b-821f-da156bbc8731.png)
* In this file I found the root password which is: **pippintook** which I can use to gain root access on the pippin.shire.local and it also works for the peregrin.took user
* Now you can get into pippin as an authorized user:
> ![image](https://user-images.githubusercontent.com/56058382/139470253-6a780835-30e0-4871-853d-61c8a877c496.png)

## Elevation

## Reflection
 

# Floating Lab - Penetration Testing