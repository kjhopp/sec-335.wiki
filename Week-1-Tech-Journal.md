# Week 1 Lab: Kali Linux

# # Chrome Remote Desktop
* on the Kali machine add the remote desktop chrome extension to chrome
* then add the device onto your Google account's remote desktop and set a pin and name for it
* make sure to log out of the Kali machine before remoting into the machine on your chrome on your computer
* use default on the remote desktop and then you are good to go in that

# # Adding Wireguard to the Kali VM
> └─$ sudo sudo nmcli connection import type wireguard file wg0.conf
* this command takes the w0.conf file to install/setup the wireguard VPN connection for the 10.0.0.0 network
* make sure to be on the desktop in the terminal
