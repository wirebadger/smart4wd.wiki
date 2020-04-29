This is an ongoing experiment with robotic control, navigation and, ultimately collision avoidance.  Be warned that it is an experiment, is totally unsupported and there are things that do not work.  I will try to keep the repo clean enough to build but no guarantees!

![Three Quarter Front View][ThreeQuarterFrontView]

There are more photos [here][3] and see the [parts list][1] page for the components.

Drop down the 'Pages' list on the right to see all the Wiki pages

The platform is logically very similar to a differential two-wheel-drive and steering is accomplished by changing the relative speeds of the wheels on each side.  There is however a lot of wheel slip, as anyone who has driven a skid steer Bobcat around their garden will tell you.  The slip means that odometry from the wheels is of limited use.  My current goal is to fuse the encoder readings with LIDAR derived location and data from the accelerometer and gyroscope.

The on-board processor, an ESP32, interfaces to all the sensors and takes input from the PS2 controller.  It also publishes and subscribes to [ROS][2] messages over WiFi allowing remote and autonomous control.

[ThreeQuarterFrontView]: https://github.com/wirebadger/smart4wd/blob/master/images/ThreeQuarterFront.jpg "Three Quarter Front View"

[1]:https://github.com/wirebadger/smart4wd/wiki/Parts-List
[2]:https://www.ros.org/
[3]:https://github.com/wirebadger/smart4wd/wiki/Gallery

