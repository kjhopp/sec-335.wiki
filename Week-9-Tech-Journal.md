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

### User Flag
### Root Flag
### How might the vulnerabilities be mitigated by the systems administrator and developer?

## Reflection
### What gave you trouble with this Target?  What did you need assistance with?
