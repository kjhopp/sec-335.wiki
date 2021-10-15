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
* Unshadow utility to create a file that is usable by JtR and crack the unshadowed file hashes by using JtR
* ![image](https://user-images.githubusercontent.com/56058382/137428403-877fabad-6c22-4833-b89c-562b7bc405bb.png)
* ![image](https://user-images.githubusercontent.com/56058382/137428431-fdc422da-8c9e-4f46-9420-b53969090e4b.png)

## Reverse Engineer the 

# Troubleshooting
> 

# Reflection
> What do you think about password generators and managers now? After this lab, I think that password generators and managers are essential to keeping your accounts safe as common passwords are easy to guess. 

