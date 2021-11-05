# Weevely
> This was an alternative to simple-backdoor.php that is more stealthy. Basic IDS/IPS systems cannot detect the "shell-like" behavior of the commands that access the sensitive files like /etc/passwd

* Use .php file from last lab with the following contents:
> ![image](https://user-images.githubusercontent.com/56058382/139457992-9e5b8e7f-525e-4112-bd98-eef3f069525d.png)
* ftp into the pippin.shire.local with 10.0.5.25 ip address
* Use anonymous as the user and you don't need to enter a password
> ![image](https://user-images.githubusercontent.com/56058382/139458043-87ab0f8f-bb44-493a-84e8-b7cc913ac5cd.png)
* Change to the /upload directory and then upload the ollie.php file there:
> ![image](https://user-images.githubusercontent.com/56058382/139458239-0349f21d-72d5-45d0-a04d-9332c9c74a39.png)
* You should be able to see the contents on ollie.php doing the following:
> ![image](https://user-images.githubusercontent.com/56058382/139458431-1c139e6d-c67d-4d2f-9e8b-27c7cf754f12.png)
* Take a WireShark capture and there should be an HTTP protocol that looks like this:
> ![image](https://user-images.githubusercontent.com/56058382/139458596-80e71d32-a13b-4c88-a977-43aaf8ab2186.png)
* TCP stream should look like this:
> ![image](https://user-images.githubusercontent.com/56058382/139458736-c381b526-7855-4225-ad15-61bccb849220.png)

### Look into Weevely
> ![image](https://user-images.githubusercontent.com/56058382/139459013-2fe123ce-361e-41fe-9681-e7d6c21f0c47.png)
* Take that weevle.php file and upload it via ftp to pippin
> ![image](https://user-images.githubusercontent.com/56058382/139459124-4a91da32-fef1-47dc-96cd-fa865eb852da.png)
* Connect to the server on Kali
> ![image](https://user-images.githubusercontent.com/56058382/139459355-fd76483d-5dff-4ec3-990c-1fc28a00eabe.png)
* Now you should have access to pippin
* Should have access to /etc/passwd:
> ![image](https://user-images.githubusercontent.com/56058382/139459450-9cb0060a-5449-47bf-a6c0-d8cb68669195.png)
* TCP Stream looks like this:
> ![image](https://user-images.githubusercontent.com/56058382/139459536-efc71440-60d9-4f0f-b9fd-501f41f4360e.png)


## Reflection
> This lab was an introduction to Weevely and went pretty well for the most part. The only issue I had was making sure I was in the /upload directory on the 10.0.5.25 machine, which is mainly be attributed to my lack of coffee and energy the morning in class when I completed this lab. It was a good refresher on the web shell lab that we did last week and learned some useful skills with Weevely which I found to be a lot easier to use than our last lab where we worked with just web shells. 
> Source: [https://medium.com/@azsecured/php-backdoor-with-weevely-post-exploitation-37e6788e9c14](https://medium.com/@azsecured/php-backdoor-with-weevely-post-exploitation-37e6788e9c14)

# Reverse Shells
> Reverse Shell happens when the target is convinced to connect to the attacker
## Bash Reverse Shell on Linux
* Use sec335-rocky(10.0.17.208) from the Kali machine using ssh (same as cyber.local credentials)
* Replace DHCP address for the Kali VM eth0 address
* Have nc listener on the 4449/tcp port on the Kali machine
> ![image](https://user-images.githubusercontent.com/56058382/140444401-9d3eaa54-a04a-495b-a0a0-559d9662e7d4.png)

## Traffic Analysis of Bash Reverse Shell
* Run wireshark capture with a filter on the 4449/tcp
* Then capture a command entered through the netcat session on kali
> ![image](https://user-images.githubusercontent.com/56058382/140445307-1146f330-d030-47f5-929e-f41b0f1deaa0.png)
* Contents of .sh file:
> ![image](https://user-images.githubusercontent.com/56058382/140445388-43a962d8-8fab-4de1-baa0-bbfc6758ea74.png)
* bandit.php file has the same contents as simple-backdoor.php:
> ![image](https://user-images.githubusercontent.com/56058382/140445644-dd9fefd2-f014-4094-ba0e-ee37b2f4a5fd.png)
* Leveragie an uploaded webshell on pippen and run a command to connect back to the listener:
> ![image](https://user-images.githubusercontent.com/56058382/140445861-905c659c-4fce-41f4-a974-0f919d469594.png)

## Windows Powershell Reverse Shell
* Use the following powershell code and change the ATTACKERIP and ATTACKERPORT to the eth0 IP for Kali and the port 4449 assignment to the netcat listener
> ![image](https://user-images.githubusercontent.com/56058382/140446176-008181d1-4794-487e-96b9-09e4367890a6.png)
* With Windows Defender enabled you will get this output:
> ![image](https://user-images.githubusercontent.com/56058382/140446237-d96e60a2-74c5-4b92-a249-017b8a57782e.png)
* Access the windows system on the sec335-wan (the one we set up earlier in the year)
* Turn off Windows Defender through the Windows Security and the output of the command should look like this (make sure to have netcat running)
> ![image](https://user-images.githubusercontent.com/56058382/140446910-4ffd7e27-c325-4e1d-9872-6a5dc532fcb4.png)
> ![image](https://user-images.githubusercontent.com/56058382/140447089-be48b24f-9192-4c37-a1c4-9946e6358e9d.png)
* Here is an example of a python command for the pippin target:
> ![image](https://user-images.githubusercontent.com/56058382/140447196-f80622b7-f6b0-4b92-af4a-30e4e4dc093f.png)

## Reflection
> In my bandit5.sh file in the second deliverable, I accidentally had -0 in the file when it was supposed to be 0, which took me a while to realize and made the lab take a little bit longer than it should have. I also need to remind myself to put the netcat listener on, which I forgot to do a lot, maybe put a sticky note next time. Lastly, I need to pay attention to my syntax especially when working with the python script and making sure I put the right information in the right place. 

