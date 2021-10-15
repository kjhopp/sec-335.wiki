# Password Cracking -- Linux

## About the Lab
> In this lab we learn how to derive passwords from hashes on an exploited system against the apache-secure.shire.local (10.0.5.20)

## Contents of /etc/passwrd and /etc/shadow
* Shows the hash of the passwords on the root user on the exploited system
* ![image](https://user-images.githubusercontent.com/56058382/137426079-3b48d8b7-5ddc-4cb9-9662-caef6f2eca99.png)
* ![image](https://user-images.githubusercontent.com/56058382/137426116-8630562d-fb78-47ce-9182-b964cf7be113.png)


## Hashing Algorithm Being Used on the Server
> SHA-512 is the hashing algorithm being used on the server. SHA-512 is used to convert text into a fixed size string and each output is 512 bits. The type field is $6$ which indicates that the hashing algorithm is SHA-512.

* Copy the /etc/passwd and /etc/shadow on the exploited system in the week 6 directory on the Kali machine as 3userpasswd.txt and 3usershadow.txt

## Shadow Entry
* Donna's Shadow Entry:
* ![image](https://user-images.githubusercontent.com/56058382/137426562-be9a35b2-0a9a-4c85-878d-9cb80b1294b6.png)
* The first blue square on the left is the salt
* The blue square on the right is the hashed salt and password

## Jack the Ripper
* The following files are what we will use to unshadow a utility to create a file that can be used by JtR
* ![image](https://user-images.githubusercontent.com/56058382/137428589-3407e294-8558-4050-8404-d8b9f23bc01c.png)
* Unshadow utility to create a file that is usable by JtR and crack the unshadowed file hashes by using JtR
* ![image](https://user-images.githubusercontent.com/56058382/137428403-877fabad-6c22-4833-b89c-562b7bc405bb.png)
* ![image](https://user-images.githubusercontent.com/56058382/137428431-fdc422da-8c9e-4f46-9420-b53969090e4b.png)

## Reverse Engineer the Shadow File Using Python
* I used Donna's shadow entry:
* ![image](https://user-images.githubusercontent.com/56058382/137428917-f3582f4c-271e-42d7-a824-b3162ef335dd.png)

## Hashcat to Crack Hashes
* `hashcat -m 1800 -a 0 -o cracked.txt 3usershadow.txt /usr/share/wordlists/rockyou.txt`
* Make sure to unzip the rockyou.txt file -- `gzip -d file.gz`
* The cracked hashes show up in the cracked.txt file 
* -m is the method that is producing the hash
* ![image](https://user-images.githubusercontent.com/56058382/137429342-30267bfc-075e-4794-af32-6a95ee614967.png)

# Troubleshooting and Tips
> When you make a directory as /week6 it makes it owned by root / is the root directory and when you make a directory as week6/ it is in the user's directory

# Reflection
> **What do you think about password generators and managers now?** After this lab, I think that password generators and managers are essential to keeping your accounts safe as common passwords are easy to guess. Once seeing how easy it is to scan an exploited system's accounts against the most popular passwords as shown by this lab. 

