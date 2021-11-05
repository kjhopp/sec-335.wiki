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
* Upload a test file onto pippin
* FTP connection on 10.0.5.25 (pippin)
> ![image](https://user-images.githubusercontent.com/56058382/139467162-09a58205-f9f8-4fa3-9508-3369b8655647.png)
* Transfer the LocalSettings.php file to Kali machine:
> ![image](https://user-images.githubusercontent.com/56058382/139467335-cdd641f5-60c9-4c12-8540-c5e737e9283b.png)
* Then upload ollie.php (which was just a small test file that I have on the Kali machine) in the /upload directory with the following command:
> ![image](https://user-images.githubusercontent.com/56058382/139467709-2af0d1be-73cc-43ed-82b6-17e6192c39f6.png)
* The following should be seen:
> ![image](https://user-images.githubusercontent.com/56058382/139468056-1e5e4e38-34e3-4412-86c9-6ec0eb0d0336.png)

## Output of /etc/passwd contents
* Rename the simple-backdoor.php file to ollie.php (or any other name)
> ![image](https://user-images.githubusercontent.com/56058382/139468516-dd504287-7058-4026-b853-d41b560355b6.png)
* Contents of the ollie.php file should look like this:
> ![image](https://user-images.githubusercontent.com/56058382/139468597-1a3decd6-9a76-4d51-9e05-230e2f6d23c9.png)
* Through FTP, upload the ollie.php file in the /upload directory with the `put ollie.php` command
* Then on the webshell if you use the following URL, you can see the contents of /etc/passwd by using `cat /etc/passwd`
> ![image](https://user-images.githubusercontent.com/56058382/139468874-0f0966a5-d86a-43f4-babe-7d1cb88722ac.png)
* Through this file I found the hostname of one of the users on the pippin.local.shire network: **peregrin.took**

## Loot
* First find the /var/www/html/LocalSettings.php using a curl command and pipe into a new file on the Kali local machine:
> ![image](https://user-images.githubusercontent.com/56058382/139469878-5eee11df-e43e-4906-b76a-fb4378bc5e5e.png)
* The contents of that piped file should look like this:
> ![image](https://user-images.githubusercontent.com/56058382/139470040-c737a56d-a8eb-478b-821f-da156bbc8731.png)
* In this file I found the root password which is: **pippintook** which I can use to gain root access on the pippin.shire.local and it also works for the peregrin.took user
* Now you can get into pippin as an authorized user:
> ![image](https://user-images.githubusercontent.com/56058382/139470253-6a780835-30e0-4871-853d-61c8a877c496.png)

## Elevation
* Now under the MariaDB service using mysql, you can access different tables and databases within MariaDB
* In the MediaWiki_DB table you can fine the hashed password of the admin:
> ![image](https://user-images.githubusercontent.com/56058382/139470572-b3117d52-7063-4d2d-8336-1feb5272f4b5.png)
* Then through sources I found that you need to condense down this hashed Admin Password and then you are left with this password:
> ![image](https://user-images.githubusercontent.com/56058382/139470679-1adbec16-9791-413b-9287-d097fe6fddbb.png)
* Now you can use hashcat with this admin password to hashcrack the password
* I used the following hashcat command on the Kali machine to try to crack the password:
> ![image](https://user-images.githubusercontent.com/56058382/139470864-7e2669e0-ec2f-40a0-bd0d-f591068bfad9.png)
* Once the password was cracked after about 40 minutes these were my results:
> ![image](https://user-images.githubusercontent.com/56058382/139470935-07a6857c-6c52-4e54-be93-b93be360ad4e.png)
* Now I can access root and access the root flag:
> ![image](https://user-images.githubusercontent.com/56058382/139471032-36e07501-ded5-4737-a0ca-7ba4d49992aa.png)

## Reflection
> In this lab there was a lot of guessing and testing out different syntax and looking within different directories. The main issue I ran into was first learning how to remotely execute code as it was a lot different than I am used to with regular command line. I also have to be careful about my syntax because that was the main reason a lot of my commands did not work. Another mistake I had was I kept forgetting to view my files via webshell in the /upload directory
> Pippin's Sysadmin made many mistakes in configuring and setting up the pippin machines. The first thing I found was that they were using a very dated version of FTP and the vsftpd version came out back in 2012. Then with the FTP as well you can log in with anonymous and no password which overall is not a great security practice. They also did not set up the MariaDB service very well as that was easy to get into as well once we had access. It probably isn't a good idea to have as much access via FTP and maybe don't allow people to upload files via the service. Another good practice that they did not implement was that you should not be able to ssh via the root user, but you were able to do that on 10.0.5.25. 

## Video Demonstration
* [https://drive.google.com/file/d/19L0O0vmDZ0ALqafkTOu_GHMFuCaqNJyI/view?usp=sharing](https://drive.google.com/file/d/19L0O0vmDZ0ALqafkTOu_GHMFuCaqNJyI/view?usp=sharing) 
* [https://drive.google.com/file/d/11qkmS8Fcz01Xy-TK7bRDolBS7bYVljLg/view?usp=sharing](https://drive.google.com/file/d/11qkmS8Fcz01Xy-TK7bRDolBS7bYVljLg/view?usp=sharing)
* [https://drive.google.com/file/d/19RPpiwsVAsysCdNSQ7sEaHnuRgbYT9-n/view?usp=sharing](https://drive.google.com/file/d/19RPpiwsVAsysCdNSQ7sEaHnuRgbYT9-n/view?usp=sharing)

# Floating Lab - Penetration Testing