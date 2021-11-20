# Lab 10.1 - Linux - Permission Vulnerabilities
## suid programs
* This C program prints out the effective user name of the running process, not the user that is invoking the process:
```
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 Illustrate SUID Programs
* based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure run the following
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/

int main(int argc, char *argv[])
{
  struct passwd *pw;
  uid_t uid;
 
  uid = geteuid ();
  pw = getpwuid (uid);
  if (pw)
    {
      puts (pw->pw_name);
      exit (EXIT_SUCCESS);
    }
  else
  {
     puts ("Error");
     exit (EXIT_FAILURE);
  }
}
```
* Put the above code in a file called effectiveuser.c and then execute the code as a normal and sudo user with the following commands:
`gcc effectiveuser.c` `./effectiveuser` `sudo ./effectiveuser`
* ![image](https://user-images.githubusercontent.com/56058382/141500798-e778c73b-6903-41e8-a3ed-13befa4c0134.png)
* Below are the octal (numeric) permission of the effectiveuser program `ls -l` will show these permissions
* ![image](https://user-images.githubusercontent.com/56058382/141501589-4ec13131-ef2e-48a4-9de6-0ccf594b7e00.png)
* Use ls-l for `/usr/bin/passwd` and the stats should show that the suid bit is 4755
* ![image](https://user-images.githubusercontent.com/56058382/141501841-dcabed94-217b-446d-8723-87c1d32e90f6.png)
* Now change the ownership of the c program executable to be owned by root in the group root with the command: `sudo chown root:root effectiveuser`
* Then the output of the following commands should look like this:
* ![image](https://user-images.githubusercontent.com/56058382/141502956-00808218-6ea4-45c7-9ac9-8e1fd2d9f9ad.png)
* The `sudo chmod u+s effective user` command should add a suid bit to the program
* Now when you search suid programs on the machine you will find that effective user is a program under there:
* ![image](https://user-images.githubusercontent.com/56058382/141503969-2d5428f1-cdee-43c2-aa31-c6e7e701dd49.png)
## Hidden SUID Program on Rocky
* There is a suid program hidden on rocky which I was able to find with the `find / -perm /4000 2>/dev/null` command:
* ![image](https://user-images.githubusercontent.com/56058382/142332234-ddca96e5-48bb-4a23-b359-c591e5d6e5db.png)
* The SUID program was `/usr/bin/sec335suidprogram`
## World Writable Linux Files
* Create own world-writable file called `/etc/test.txt`
* Use `sudo chmod o+w /etc/test.txt` command to make it world-writable
* ![image](https://user-images.githubusercontent.com/56058382/142332502-a72b2d74-fe7b-458e-9577-b332d3d44389.png)
* There is a world-writable file hidden on rocky -- how to find it:
* Use the `find / -perm -o+w -type f 2>/dev/null`
* The file is called `/usr/share/sounds/obvious.conf`

# Lab 10.2 - Exploiting Nan-Curunir
## Target IP Address
![image](https://user-images.githubusercontent.com/56058382/142351652-35c1a634-c21f-432e-a26e-e9a9756053b4.png)
![image](https://user-images.githubusercontent.com/56058382/142351731-da6cd745-ca14-4a54-a3ff-8742d727fe99.png)
## Open Ports
![image](https://user-images.githubusercontent.com/56058382/142352075-9c502efb-45f6-44d6-a5aa-026c0fe62821.png)
## Discovered Vulnerabilities

## How you achieved a foothold
## How you achieved root/Administrative level compromise
## User Flag
## Root Flag
## How might the vulnerabilities be mitigated by the system administrator?
## Reflection

