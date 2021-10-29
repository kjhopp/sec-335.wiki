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
> This lab was an interoduction to Weevely and went pretty well for the most part. The only issues I had was making sure I was in the /upload directory on the 10.0.5.25 machine, which is mainly be attributed to my lack of coffee and energy the morning in class when I completed this lab. It was a good refresher on the webshell lab that we did last week and learned some useful skills with Weevely which I found to be a lot easier to use than our last lab where we worked with just webshells. 
> Source: [https://medium.com/@azsecured/php-backdoor-with-weevely-post-exploitation-37e6788e9c14](https://medium.com/@azsecured/php-backdoor-with-weevely-post-exploitation-37e6788e9c14)

# Reverse Shells
