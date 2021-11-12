# Lab 9.2 - Exploiting Gloin
### Target IP Address
![image](https://user-images.githubusercontent.com/56058382/141396989-a3c2cc57-c73d-4b77-b9f1-600bc95882bb.png)
* I got the following IP addresses in the nmap scan: 10.0.5.20, 21, 23, 25, 31, 32 
* The 10.0.5.31 IP address happened to be gloin.shire.local server after testing out the IP addresses I was unfamiliar with with nslookup:
* ![image](https://user-images.githubusercontent.com/56058382/141396642-d0e42935-de3a-48e7-ac11-38ff7f7b2702.png)
### Open Ports
* NMap scan on 10.0.5.31:
* ![image](https://user-images.githubusercontent.com/56058382/141397299-b7bce532-7985-4e63-88de-583013fe952b.png)
### Discovered Vulnerability
* 443 https -- when I found the website for the entrance exam it seemed like I could use SQL injection
### How you achieved a foothold
* Went https://10.0.5.31 and it brought me to the following screen:
* ![image](https://user-images.githubusercontent.com/56058382/141397461-755fe485-144c-40d0-95c8-00fc95b925b0.png)
* Then use `' or 1='1` (SQL injection) to gain access:
* ![image](https://user-images.githubusercontent.com/56058382/141397655-ea1edbdd-f66a-4d23-868f-61b290e665ad.png)
### How you achieved root/Administrative level compromise
> `https://10.0.5.31/entrance_exam/take_exam.php?id=%27+UNION+SELECT+1,username||%27;%27||password,3,4,5,6,7+FROM+admin_list;`
* Went to link above and got the following hash:
* ![image](https://user-images.githubusercontent.com/56058382/141398316-329e00fc-5e2a-4405-90c7-b64f3270a7c3.png)
* That hash looked like MD5 so I went to a an online converter and found the the password was the following:
* ![image](https://user-images.githubusercontent.com/56058382/141398520-b227ee9e-ed07-4d61-bdd3-324cd5edde6c.png)
* Then I was able to ssh into the gloin.shire.local server as Adminsitrator (since it is Windows) and the password above
* ![image](https://user-images.githubusercontent.com/56058382/141398618-8011ad22-cfcd-460b-9132-3331fa0d526f.png)
### User Flag
* I had to go to the gloin directory
* Here are the contents of the user-flag.txt:
* ![image](https://user-images.githubusercontent.com/56058382/141398678-c38a35d5-b864-4608-a14e-d89d078c4421.png)
### Root Flag
* In the initial ssh you are in the correct directory:
* Here are the contents of root-flag.txt:
* ![image](https://user-images.githubusercontent.com/56058382/141398810-904e5bdd-685b-4976-9b38-bce90ed9d30a.png)
### How might the vulnerabilities be mitigated by the systems administrator and developer?
> The systems administrator and developer should be aware of these SQL injections and prevent those from being used in the future by sanitizing the input. Also they should store the password with a different hash than md5 -- use sha512 or something better since in previous labs that took a very long time to crack and had to use hashcat.
## Reflection
> Once I had access to the 10.0.5.31 site with the entrance exam and was able to login with the SQL injection as a non-elevated user it took me a while and a lot of searching online how to find the Administrator password. But once I was able to find that URL that gave the hashed password it was very easy. The only other difficulty I had was with the admin username on SSH. I forgot that Windows admin account is called Administrator so after trying admin and a few other usernames I realized my mistake. 