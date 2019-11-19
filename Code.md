# Installation

## Arduino IDE and board support package
Download Arduino IDE from Arduino.cc website
Under File->Preferences->Additional Boards Manager add
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
Under Tools->Board->Boards Manager install the ESP32 by Espressif systems package

Optional: install VSCode and the Arduino extension (this is my preferred environment).

In either the Arduino or VSCode IDE, select the DOIT ESP32 DevKit V1(esp32) board and the com port (connect your board and use device manager if you're having trouble working out which port its on).

## Install libraries
* PS2X
* I2CDev
* MPU6050
* ros_lib 

### Installing ros_lib 
See http://wiki.ros.org/rosserial.
The process is:
1.  Clone https://github.com/ros-drivers/rosserial.git into a directory under your catkin_ws/src workspace where you build your own ros packages.  The tutorials on www.ros.org explain how to create a catkin workspace if you don't already have one.



## Clone repository
Assuming you have git installed, run this from the command line:

git clone https://github.com/wirebadger/smart4wd.git


 

