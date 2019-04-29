Welcome to the dovecopter wiki!

# Hardware connections



odroid <==> pixhawk (Serial 4 port) <br/>
emlid reach rtk <==> pixhawk (Serial 2 port) 


# General steps for setting up and flying dovecopter


* make sure the center of mass is balanced and centered. Check this by checking of the drone tips to one side more than the other. If so, make the battery base/aliminum plate to adjust and lock the COM.




# PX4 flight stack firmaware build and deploy to Pixhawk_v2 controller

* Install toolchain and dependencies [here](https://dev.px4.io/en/setup/dev_env_linux.html)
* build the firmware based on the hardware we have (we have Nuttx based pixhawk v2[this](https://docs.px4.io/en/flight_controller/pixhawk.html)) [here](https://dev.px4.io/en/setup/building_px4.html)
* upload firmware via terminal or via qgroundcontrol


# Simulators (and procedure for each)

### Microsoft AirSim with PX4 flight stack
AirSim uses the UnrealEngine to simulate the 3D environment. We need an account there so they provide the code.
* Register at [UnrealEngine.com](https://www.unrealengine.com) for a free developer account
* Connect your GitHub account to the unreal engine account you created (done at your profile on unrealengine.com)
* clone the UnrealEngine `git clone -b 4.18 https://github.com/EpicGames/UnrealEngine.git` \
**Note:** at the time of making this wiki, version 4.18 is only supported on linux for AirSim.
* build it \
` cd UnrealEngine`\
` ./Setup.sh  `\
`./GenerateProjectFiles.sh `\
` make`

* Check that the engine is working by launching the editor: \
`cd UnrealEngine/Engine/Binaries/Linux/ ` \
`./UE4Editor`

* Now clone AirSim and build it \
`git clone https://github.com/Microsoft/AirSim.git` \
`cd AirSim` \
`./setup.sh` \
`./build.sh` 

* Setup and build the Unreal environment for AirSim \
-start the UnrealEngine editor \
`cd UnrealEngine/Engine/Binaries/Linux/UE4Editor` \
`./UE4Editor`
-Click on Projects tab, Browse button and then navigate to `AirSim/Unreal/Environments/Blocks/Blocks.uproject` \
-If you get prompted for incompatible version and conversion, select In-place conversion which is usually under "More" options. \
-If you get prompted for missing modules, make sure to select No so you don't exit. \
-Finally, when prompted with building AirSim, select Yes. \
-Press the Play button in Unreal Editor.



* refer to [UnrealEngine wiki](https://docs.unrealengine.com/en-us/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow) and/or [AirSim wiki](https://microsoft.github.io/AirSim/docs/build_linux/) for more info.
***


# Dovecopter parameters (for serial connections)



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



* install linux image on emmc (ubuntu mate 16.04)
* install DroneKit-python (DKPY2.0) and the dependencies below

`sudo apt-get update  `\
`sudo apt-get install screen python-wxgtk2.8 python-matplotlib python-opencv python-pip python-numpy python-dev libxml2-dev libxslt-dev python-lxml`  \
`pip install future `\
`pip install pymavlink ` \
`pip install mavproxy ` \
`pip install dronekit`  \
`pip install dronekit-sitl` 

* setup odroid access point to connect to it and ssh into drone for dev. Follow steps at odroid wiki [Odroid Wireless AP wiki](https://wiki.odroid.com/accessory/connectivity/wifi/wireless_ap_mode) for odroid xu4, running ubuntu mate 18.04 kernel 4.x, wifi module 3

* enable auto-login, add \ `autologin-user=odroid` in the file /etc/share/lightdm/lightdm.conf.d/50-slick-greeter.conf` \
* add the following lines to /etc/rc.local and wifi AP starts automatically \
`sudo ifconfig wlan0 192.168.1.20 #make sure the ip address is the same as the once used in /etc/network/interfaces.d` \
 `sudo service hostapd start` \
 `sudo service dnsmasq start` \
* since hotspot only works with etc plugged in, change the timeout value in /etc/dhcp/dhcpclient.conf to 5 or 10
* ssh into odroid: \ `ssh odroid@192.168.1.20`
* add the following to the ./bashrc file so mavproxy runs automatically at boot
`if screen -list | grep -q "MavProxy"; then` \
 `echo "MavProxy is already running"`\
`else`\
 `cd /home/odroid`\
 `screen -L -d -m -S MavProxy -s /bin/bash mavproxy.py --master=/dev/ttyUSB0 --baudrate 1500000 --out udpbcast:192.168.1.255:14550 --aircraft DoveCopter`\
 `#python /home/odroid/GitHub/ardupilot-balloon-finder/scripts/colour_finder_web.py #ONLY USE THIS IF YOU WANT A SCRIPT TO RUN ON LAUNCH`\
 `echo "started MavProxy type screen -x to view"`\
`fi`
* to find all ip address connected to network  `nmap -sP 192.168.1.20/24`