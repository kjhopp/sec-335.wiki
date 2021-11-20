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
## Penetration Testing Report
> [Report](https://docs.google.com/document/d/1OQn0I9ROusxQi1GvBEgLoXMIUAeTZKCdBLWJMY7-CQo/edit?usp=sharing)
## Reflection
> This exploit was a little difficult at first when I could not get rsmangler and hydra to guess the password, but then after looking at the hint I was able to get the password and guess the username. Another issue that took up a lot of time was figuring out the syntax once I had the Remote Code Execution. I did ask a fellow classmate on how they were able to gain access once they had the remote execution and they told me they used Weevely, which ultimately did not work for me so I used the one line bash and ncat to gain access to 10.0.5.32. In the process of trying to get Weevely to work I did make a lot of .PHP files and users on the /etc/passwd directory so I need to learn how to do that without creating that many users and .PHP files. 
![image](https://user-images.githubusercontent.com/56058382/142739446-4b70c2da-251d-4fe5-a180-3c1f3d095604.png)
