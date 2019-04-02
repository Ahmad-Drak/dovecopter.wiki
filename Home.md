Welcome to the dovecopter wiki!

# Hardware connections

***

odroid <==> pixhawk (Serial 4 port) <br/>
emlid reach rtk <==> pixhawk (Serial 2 port) 


# General steps for setting up and flying dovecopter

***
* make sure the center of mass is balanced and centered. Check this by checking of the drone tips to one side more than the other. If so, make the battery base/aliminum plate to adjust and lock the COM.

# Simulators (and procedure for each)

***


# dovecopter parameters (for serial connections)

***

###  For emlid reach rtk unit (rover)
* GPS_TYPE2 : 1 (1 means auto conection i.e will automatically find out that messeges are ERB)
* SERIAL2_PROTOCOL : 5 (meaning GPS)
* SERIAL2_BAUD : 57 (same as baud setup in the base emlid unit)
* GPS_AUTO_SWITCH : 1 (auto switch to best GPS solution)
* GPS_INJECT_TO : 1 or 127 (1 means second gps unit (emlid) 127 means all unites)

###  For odroid xu4 companion PC
* SERIAL4_PROTOCOL : 1
* SERIAL4_BAUD : 1500000


# Setting up Odroid

***

* install linux image on emmc (ubuntu mate 16.04)
* install DroneKit-python (DKPY2.0) and the dependencies below

`sudo apt-get update  
sudo apt-get install screen python-wxgtk2.8 python-matplotlib python-opencv python-pip python-numpy python-dev libxml2-dev libxslt-dev python-lxml  
pip install future  
pip install pymavlink  
pip install mavproxy  
pip install dronekit  
pip install dronekit-sitl  `

* setup odroid access point to connect to it and ssh into drone for dev. Follow steps at odroid wiki [Odroid Wireless AP wiki](https://wiki.odroid.com/accessory/connectivity/wifi/wireless_ap_mode) for odroid xu4, running ubuntu mate 18.04 kernel 4.x, wifi module 3

* enable auto-login, add `autologin-user=odroid` in the file /etc/share/lightdm/lightdm.conf.d/50-slick-greeter.conf
* add the following lines to /etc/rc.local and wifi AP starts automatically `sudo ifconfig wlan0 192.168.1.20 #make sure the ip address is the same as the once used in /etc/network/interfaces.d  sudo service hostapd start  sudo service dnsmasq start`
* since hotspot only works with etc plugged in, change the timeout value in /etc/dhcp/dhcpclient.conf to 5 or 10
* ssh into odroid: `ssh odroid@192.168.1.20`
* add the following to the ./bashrc file so mavproxy runs automatically at boot
`if screen -list | grep -q "MavProxy"; then
 echo "MavProxy is already running"
else
 cd /home/odroid
 screen -L -d -m -S MavProxy -s /bin/bash mavproxy.py --master=/dev/ttyUSB0 --baudrate 1500000 --out udpbcast:192.168.1.255:14550 --aircraft DoveCopter
 #python /home/odroid/GitHub/ardupilot-balloon-finder/scripts/colour_finder_web.py #ONLY USE THIS IF YOU WANT A SCRIPT TO RUN ON LAUNCH
 echo "started MavProxy type screen -x to view"
fi`
* to find all ip address connected to network `nmap -sP 192.168.1.20/24`