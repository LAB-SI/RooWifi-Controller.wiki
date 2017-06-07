Welcome to the RooWifi-Controller wiki!

# How does RooWifi Controller work ?
## Recover data from sensors.
RooWifi has two external accessible files that allow developers the ability to perform a reading of the various sensors of the robot. There are two methods, with the XML File, or the JSON File.
The address of the XML file is:

> http://Roomba_Wi-fi_Remote_IP/roomba.xml

The address of the JSON file is:

> http://Roomba_Wi-fi_Remote_IP/roomba.json

Each 500ms, theses files are updated with the new values of sensors, so, you can redownload it :P

Personally, I use the XML File to get data from the sensors. You need to use what we call an "XML Parser" who extract values of specific elements.

## Use the CLEAN, DOCK and SPOT buttons.
The device has and accessible URL able to transmit using GET method the different robot buttons as parameters and it returns an answer in plain text depending on the operating result. There is three differents "emulated buttons" you can use, CLEAN, DOCK and SPOT. Here are the addresses of them:

> http://Roomba_Wifi_Remote_IP/roomba.cgi?button=CLEAN

> http://Roomba_Wifi_Remote_IP/roomba.cgi?button=SPOT

> http://Roomba_Wifi_Remote_IP/roomba.cgi?button=DOCK

Well, in your code you can make a GET method with theses URL, and download the result (1 or 0) to make a positive or negative response if your Roomba Vacuum Cleaner is working good.

## Manually control your Roomba Vacuum Cleaner with a Joystick.
To manually control your Roomba Vacuum Cleaner, you have to use the method exposed before, the GET method. 

First, you must declare to the RooWifi card that you want to manually control the dirrection with this link:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=h

To go right, left, before, behind you can use theses links:

To go ahead:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=a

To go behind:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=l

To go left:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=c

To go right:

> http://Roomba_Wifi_Remote_IP/rwr.cgi?exec=f

# Sources
http://www.roowifi.com/wp-content/uploads/RwRemote_User_Guide_v2_rev15.pdf