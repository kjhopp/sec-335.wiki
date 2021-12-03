# Lab 12.1 Pivoting and Port Forwarding

## Pivoting
You can ssh into a machine on the .shire network that we already have access to and then pivot from there to ssh into nancurnir:
> ![image](https://user-images.githubusercontent.com/56058382/144638067-36fba4d5-6b55-420c-b1ce-4cffaa029e4b.png)

## SSH Single Port Forwarding
* Forward a single port from remote system to remote system and use a machine/user we already have access to to connect such as peregrin.took and create a tunnel between kali and peregrin.took
* Use the local bind port 8000 for the kali that is at the end of the tunnel
* Then traffic going through the tunnel is then redirected to the nancurinir ssh port (was unable to ssh from our kali machine) and make sure we know the password and name of a user
* We can ssh using the account nancurnir to the local port 8000 and the traffic is then sent through the tunnel to the pivot point and then back out to nancunir and back to our kali machine
* This by[assed nacurnir's ufw firewall that had a simple source IP filter
* ![image](https://user-images.githubusercontent.com/56058382/144638151-197e9625-5a00-47c6-9586-4ee6c7c80222.png)
* ![image](https://user-images.githubusercontent.com/56058382/144638227-0845dfb5-2876-49be-8dec-3c370492a8b4.png)

## SOCKS5 Proxy Configuration / Simple Port Forwarding via SSH
* Setup AWS EC2 server through AWS Classroom
* Add firefox extension FoxyProxy and go to options page
* Add SOCKS5 proxy with the following information:
* ![image](https://user-images.githubusercontent.com/56058382/144639171-2ef631f3-de98-4d26-ae07-870f4710520d.png)
* ![image](https://user-images.githubusercontent.com/56058382/144639206-13895ac5-b3ef-4cb3-ae65-1fca1319398f.png)
* Turn off aws-pivot
* Change foxyproxy to aws-pivot from original setting
* ![image](https://user-images.githubusercontent.com/56058382/144639347-120fbf4c-0c1a-4abd-9d7c-02a18b076edb.png)
* In the Desktop directory on the kali machine use teh following ssh -d command with the name of the instance on the aws console:
* `ssh -D 12345 -i aws/SEC335.pem ubuntu@ec2-54-146-180-100.compute-1.amazonaws.com`
* `netstat -ano | grep 12345`
* ![image](https://user-images.githubusercontent.com/56058382/144639477-26a588be-620b-4ea1-9a7d-780da3dfba6c.png)
* Refresh the api.ipfy.org page and it should now show instead of the original IP address:
* ![image](https://user-images.githubusercontent.com/56058382/144639618-fba62977-8c92-4a42-bc35-dfb69f393c7a.png)
* Nslookup of that ip address (54.146.180.100) should now show the aws name
* ![image](https://user-images.githubusercontent.com/56058382/144639672-898bfc77-0bbc-48d9-aacc-43b765344936.png)