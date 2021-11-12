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
* Now when you search suid programs on the machine you will findthat effectiveuser is a program under there:
* ![image](https://user-images.githubusercontent.com/56058382/141503969-2d5428f1-cdee-43c2-aa31-c6e7e701dd49.png)

# Lab 10.2 - Exploiting Nan-Curunir
