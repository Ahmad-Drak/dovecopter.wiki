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
* SERIAL4_BAUD : 1500


# Setting up Odroid

***

* install linux image on emmc (ubuntu mate 16.04)
* install DroneKit-python (DKPY2.0)
*
 `sudo apt-get update
sudo apt-get install screen python-wxgtk2.8 #might 2.8 might be depressiated, use python-wxgtk3.0 instead
sudo apt-get install python-matplotlib python-opencv python-pip python-numpy python-dev libxml2-dev libxslt-dev python-lxml
pip install future
pip install pymavlink
pip install mavproxy
pip install dronekit
pip install dronekit-sitl`