This is an ongoing experiment with robotic control, navigation and, ultimately collision avoidance.  Be warned that it is an experiment, is totally unsupported and there are things that do not work.  I will try to keep the repo clean enough to build but no guarantees!

![Three Quarter Front View][ThreeQuarterFrontView]
![ThreeQuarterRearView][Three Quarter Rear View]

## Parts
The links are to the sites where I bought my parts from but recommend you do your own searches.

### Chassis
There are many sellers offering versions of a robot car on AliExpress (or your favourite online platform) under the name of robot car, smart car or similar.  

The [chassis, wheels, motors and encoder disks][1] (but not the opto sensors) came as a package for about USD$10 delivered from AliExpress.

### Power
Buried between the motors are two PWM motor drivers.  Currently they are [these "l298"][2] drivers. They are small and cheap but I'll probably swap them out for faster FET because these drivers have a big voltage drop and long turn-off times.

The battery is a two cell LiPo I already had from a model aircraft.  It has an XT60 socket on it so you'll need the matching plug.

### CPU
The [CPU module][4] is an ESP32 running Arduino code. The main reason for choosing this is the WiFi connectivity but I generally use STM32s as I'm set up with the ST-Link debugger.

### Controller
![Controller][Controller]

I'm using a [PS2 controller][5] to manually control the robot. This one has a 2.4GHz link between the handheld part and the 'console'.  The library code is usable but was reverse engineered rather than having full information about the timing requirements. I have a PS3 Bluetooth version in the way.

### Sensors
The [wheel encoders][3] attach to the other end of each wheel axle.  Currently there a just two sensors, one on each rear wheel which is suffcient because both motors on each side are driven at the same speed.  The biggest issue is that they are single channel and not quadrature so don't give direction information. More on that later.

![Top View][TopView]

The obvious unit on top is the LIDAR[6] module.  The A1 model is not the latest and greatest but much more affordable that the more recent ones.  If your budget stretches that far you can get better range and resolution.

The IMU[7] is a 3 axis-accelerometer and 3-axis gyroscope. I'm waiting for a 9-DOF module that includes magnetometers.


### Other bits
Switch
Screws, bolts, nuts, stand-offs, crimp eyelets
Heatshrink
"Du Pont" wires
3D printer filament for the bumpers and switch housing
LiPo charger



[ThreeQuarterFrontView]: https://github.com/wirebadger/smart4wd/blob/master/images/ThreeQuarterFront.jpg "Three Quarter Front View"
[ThreeQuarterRearView]: https://github.com/wirebadger/smart4wd/blob/master/images/ThreeQuarterRear.jpg "Three Quarter Rear View"
[TopView]: https://github.com/wirebadger/smart4wd/blob/master/images/TopView.jpg "Top View"
[Controller]: https://github.com/wirebadger/smart4wd/blob/master/images/Controller.jpg "Controller"


[1]:https://www.aliexpress.com/item/32950256629.html
[2]:https://www.aliexpress.com/item/32688071115.html
[3]:https://www.aliexpress.com/item/33041014339.html
[4]:https://www.aliexpress.com/item/32985463786.html
[5]:https://www.aliexpress.com/item/32842516438.html
[6]:https://www.seeedstudio.com/RPLiDAR-A1M8-360-Degree-Laser-Scanner-Kit-12M-Range.html
[7]:https://www.aliexpress.com/item/2035920870.html
