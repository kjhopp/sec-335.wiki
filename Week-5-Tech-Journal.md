# Lab 5.1 - Password Guessing

# Overview
> In this lab we had access to cms.shire.local that had a list of faculty bios that we used in order to log into apache-secure.shire.local. In order to do so, we used password guessing/cracking techniques to get the login information

## Wordlists and Dictionaries
* cewl -- is a Custom Wordlist Generator that is included in Kali -- crawls websites and then creates a custom wordlist
* Things to look at when making a small wordlist with: unique or interesting words on the page, proper nouns, 4-5 words, right capitalization

## Mangling the Wordlist
* rsmangler -- tool that uses wordlists and then mangles them by adding leet speak, numbers, years, mix case, special characters to the words on the wordlist
* Switches disable the mangles

## Scan to Determine TCP Services
* ![image](https://user-images.githubusercontent.com/56058382/135947889-08ce263f-690e-4b59-af8f-c622a867b7b4.png)

## Bypass Authentication on the Index Page Using Medusa
* **Adam**
* ![image](https://user-images.githubusercontent.com/56058382/135948531-3b4ccabb-9171-4f89-83c4-6a50bf729f37.png)
* ![image](https://user-images.githubusercontent.com/56058382/135948736-8206b66e-9792-4f16-aef0-083d103d1535.png)
* **Joe**
* ![image](https://user-images.githubusercontent.com/56058382/135948816-8724547d-da05-47c3-b736-d0992e0312a7.png)
* **Devin**
* ![image](https://user-images.githubusercontent.com/56058382/135948973-450abc62-5dd6-4e41-bded-127e028432b7.png)
* ![image](https://user-images.githubusercontent.com/56058382/135949024-461ad471-7ae8-41cf-b44a-3b95111e8504.png)
* ![image](https://user-images.githubusercontent.com/56058382/135949055-c2c1f84a-3fa6-4692-9990-8c4f0a68dccb.png)

## Brute Forcing System Accounts
* Gain SSH login access for the accounts
* Used the following command:
* 

# Reflection
> I mainly use a password generator online to have my passwords not guessable and make sure that none of my passwords are duplicated and have them stored on my iPhone password manager if I ever need to access them. After looking on lists like rockyou, none of my passwords are on there since I do not use words or leet speak. I do think that I should keep updating and changing my password every six months or so which I do not do now. 