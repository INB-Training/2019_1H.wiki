# Welcome to Hands on lab for NDA training



## Lab Access User Guide
This guide provides instructions that allow you to access INB NDA HoL(Hands-on-Lab)


1. Please check your wireless network and connect to  ‘Intel_Network’  for SSID WiFi Network
* Make sure your wireless adapter is set to dynamically obtain an IP address 
* Connect to the wireless network
> Wifi Name: **Intel_Network**, Wifi Password: **Training**


2. Install SSH Client terminal(If SSH Client terminal is already installed, skip to step 3)
*  Windows OS(PuTTY or MobaXterm)
> Install PuTTY :
> https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

> Install MobaXterm :
> https://mobaxterm.mobatek.net/download-home-edition.html
* MacOS/Linux : Application -> Terminal
* Chrome OS : Chrome app store -> Secure Shell app


3. SSH Client terminal setting for SSH tunneling(Destination IP: Your assigned access VM)

`For PuTTY setting, launch PuTTY program, select ‘Session’ to type in the following information in red box, and then select ‘Connection’ to set options in red box, and lastly choose ‘Tunnels’ to add port forwarding setting`
> All lab user will use **‘iln1’**, Jump-host server IP address : **207.108.8.69**

> Go to 'Session'
![](https://github.com/INB-Training/2019_1H/blob/master/putty1.png)
> Go to 'Connection' -> 'Data'
![](https://github.com/INB-Training/2019_1H/blob/master/putty2.png)
> Go to 'Connection' -> 'SSH' -> 'Tunnels'
![](https://github.com/INB-Training/2019_1H/blob/master/putty3.png)
> Go back to 'Session', Don't forget to save the session to relogin(1-2-3)
![](https://github.com/INB-Training/2019_1H/blob/master/putty4.png)

4. Install NX Nomachine
https://www.nomachine.com/download/