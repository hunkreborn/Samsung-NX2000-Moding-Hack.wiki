First thing you have to do to start this hack is enable Telnet.

Since I use Windows only, I can't help with other systems, but Google can.

In Windows 10, Telnet is disabled by default.
To enable it, press Start, type optionalfeatures and press enter.
A Windows (in Windows) will open with a feel options and check boxes, find Telnet Client and enable it, press Ok and wait, it will load the files and thats it.

Now, to the camera!

Make a notepad file with the name "`autoexec.sh`"

Inside it, paste the code:

`#!/bin/sh`

`mkdir -p /dev/pts`
`mount -t devpts none /dev/pts`

`telnetd -l /bin/bash -F > /mnt/mmc/telnetd.log 2>&1 &`

`inetd /mnt/mmc/inetd.conf`

`/mnt/mmc/remote/start.sh`
`/mnt/mmc/remote/connect.sh`


Save it and place the file in the camera's SD Card.

Now, insert the SD in the camera, turn it on and wait a bit for it to load everything, a couple of seconds is fine.
Go in the camera's menu and go to Devic information, write down, you will need it later.

Next, go to the Wi-Fi menu > Email > Connect to the same network that your computer is connected. 
If everything until now goes right, it'll ask for a Sender email and Receiver, ignore this screen.

Get back to Windows, install any program that can scan the Lan for IP and addresses, I like to use the [Advanced IP Scanner](https://www.advanced-ip-scanner.com/), its free, its lite and has no spywares. Feel free to use any program/command you want. 

Now we need to get the IP address of the camera, in the program that you chose, press Scan and it should list every device connected in your LAN and WLAN, show the IP, MAC and sometimes the network card brand.
Use the MAC you got from the camera to identify it and write down the IP.

Okay, until now it was really simple, now things get more "NEO". 

`Start menu > CMD > Change the color font for Lime and HACK$$!`

In CMD, type> Telnet "Ip from camera". E.g.: Telnet 192.168.1.1.

If it opens a screen with the title "SAMSUNG LINUX PLATFORM" nx2000:/#, then you're done with Telnet. Congratulations!

Now lets start modding.