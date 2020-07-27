Welcome to the dovecopter wiki!

# Hardware connections



odroid <==> pixhawk (Serial 4 port) <br/>
emlid reach rtk <==> pixhawk (Serial 2 port) <br/>
gimbal pitch and roll connected to channel 9 and 10 on X8R transceiver (port 1 and 2) <br/>
landing gear connected to channel 11 on X8R transceiver (port 3) <br/>
X8R SBUS connected to pixhawk RC (not SBUS) <br/>

# Ip address and passwords

sequoia+: go to web browser, 192.168.47.1 <br/>
RTK gps: Rover: 10.20.130.56(?) , Base: 10.20.130.41(?), standalone: 192.168.42.1 (pass: emlidreach OR dovecopter) <br/>
Odroid: confect to it via wifi at this address 10.20.130.70(?) or maybe 192.168.60.9(?), password: dovecopter(?) <br/>
GoPro wifi: pass:goprohero1 (or maybe default pass: goprohero) <br/>

# General steps for setting up and flying dovecopter


* make sure the center of mass is balanced and centered. Check this by checking of the drone tips to one side more than the other. If so, make the battery base/aliminum plate to adjust and lock the COM.

* do all HW checks. Check the pre-flight checklist. make sure all HW is responding and healthy, including px4, cameras, multispectral, motors, telemetry link

* make sure emergency planning is done: RTL works?, emergency landing site secured? launch/landing site secured?

* check multispectral camera settings, connect to camera wifi, go to web browser enter ipaddress listed above, check the needed settings for capture

* check weather conditions and update logbook with all info


# PX4 flight stack firmaware build and deploy to Pixhawk_v2 controller

* Install toolchain and dependencies [here](https://dev.px4.io/en/setup/dev_env_linux.html)
* build the firmware based on the hardware we have (we have Nuttx based pixhawk v2[this](https://docs.px4.io/en/flight_controller/pixhawk.html)) [here](https://dev.px4.io/en/setup/building_px4.html)
* upload firmware via terminal or via qgroundcontrol
* to upload firmware via terminal \
` cd px4/Firmware`\
` make px4_fmu_v2_default #build firmware for PX4 HW. sometimes the build directory has to be deleted before a new make command`\
` make px4_fmu_v2_default upload #uploads to PX4 HW immediately`\
` make px4_sitl_default #to make the SITL firmware`\
` make px4_sitl_default jmavsim #to make the SITL firmware and launch jmavsim simulator`\
` make px4_sitl_default gazebo #to make the SITL firmware and launch gazebo simulator`\
` make px4_sitl_default gazebo_typhoon_h480 #to make the SITL firmware and launch gazebo simulator with typhoon hexa drone`\


* The syntax to call `make` with a particular configuration and initialization file is: \ 
`make [CONFIGURATION_TARGET] [VIEWER_MODEL_DEBUGGER]` \
where CONFIGURATION_TARGET: has the format [OS_][PLATFORM][_FEATURE] \
        OS: posix, nuttx, qurt \
        PLATFORM: sitl (or in principle any platform supported among the different OS: bebop, eagle, excelsior, etc.) \
        FEATURE: A particular high level feature - for example to cross-compile or to run tests. In most cases this is default. \

where VIEWER_MODEL_DEBUGGER: has the format [SIMULATOR]_[MODEL][_DEBUGGER] \
    SIMULATOR: This is the simulator ("viewer") to launch and connect: gazebo, jmavsim \
    MODEL: The vehicle model to use (e.g. iris, rover, tailsitter, etc). The environment variable PX4_SIM_MODEL will be set to the selected model, which is then used in the startup script to select appropriate parameters. It also ensures that the simulator (gazebo) loads the correct model (we explain how to find available options in the next section). \
    DEBUGGER: Debugger to (optionally) use: none, ide, gdb, lldb, ddd, valgrind, callgrind \

* Note: You can get a list of all available configuration targets using the command: `make list_config_targets`
* Note:  You can get a list of all available VIEWER_MODEL_DEBUGGER options using the command: `make px4 list_vmd_make_targets`



# Simulators (and procedure for each)

### Microsoft AirSim with PX4 flight stack (HITL)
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

NOTE: this is HITL simulation. The PX4 controller should be connected via USB to the PC, likewise for the RC.
***


### Gazebo (SITL)

* This is SITL simulation of the PX4 flight stack along with the Gazebo simulator. HITL is possible and will be covered in the next section).
* An RC (FrSky) is also used and connected via USB to the PC.
* Make sure the PX4 firmware was downloaded and built (look at firmware build section above)
* Launch gazebo and PX4 fimrware \
`cd px4/Firmware` \
`make px4_sitl_default gazebo_typhoon_h480 #launches gazebo with hexa drone` \

* You can use FrSky RC to fly the drone. Make sure the RC is plugged in via USB. 
* In Qgroundcontrol change the parameter `COM_RC_IN_MODE` to 2 (RC checks) (This is some sort of bug, usually the param value should be 1 but it didnt work.) Set param to value 2 then perform radio (not joystick) calibration. It should work now.
* If you want to use RC then launch QGC before the simulator
* For more info [https://dev.px4.io/en/simulation/gazebo.html](https://dev.px4.io/en/simulation/gazebo.html)
* For more info on the joystick [https://docs.qgroundcontrol.com/en/SetupView/Joystick.html](https://docs.qgroundcontrol.com/en/SetupView/Joystick.html)

* To build a new plugin (model, world, system, sensor plugins) for Gazebo:(to construct a geofence in gazebo for example) \
** create a new cpp file (gazebo_test_plugin.cpp) in /home/ahmad/px4/Firmware/Tools/sitl_gazebo/src and write the code of what this plugin will do (refer to [Gazebo Tutorials](http://gazebosim.org/tutorials?cat=write_plugin) and [Example tutorial](http://gazebosim.org/tutorials?tut=plugins_model&cat=write_plugin)) \
** In the CMakeLists.txt (in /home/ahmad/px4/Firmware/Tools/sitl_gazebo) add the following lines in their respective places `add_library(gazebo_test_plugin SHARED gazebo_test_plugin.cc) \
target_link_libraries(gazebo_test_plugin ${GAZEBO_LIBRARIES})` \
** Now build by invoking from a terminal (cd px4/Firmware) `make px4_sitl_default gazebo_typhoon_h480`
This 'make' call will internally invoke cmake of sitl_gazebo, setup the plugin with the naming of the cpp file, and create the .so (shared library) in the path /home/ahmad/px4/Firmware/build/px4_sitl_default/build_gazebo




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

# MISC

* to find all ip address connected to network  `nmap -sP 192.168.1.20/24`
* to start a virtual environment in python (needed for pyFlightAnaylysis) `virtualenv -p /usr/bin/python3.6 Vpy36 #do this once` then to start the virtualenvironment `source Vpy36/bin/activate` then you can cd into pyFlightAnalysis/src and 'python analysis.py'