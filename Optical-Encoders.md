The first step is to get information so I can work out the pose (location + heading) of the robot in two dimensions. If I know the distance each wheel has travelled I should be able to calculate the relative pose of the robot from its starting reference frame.

![Figure2][Figure2]

Slotted disks with opto-electronic sensors are connected to the wheel shafts and rotate at the same speed as the wheel.  The output is a pulse every time a slot passes through the sensor, or 20 counts per wheel revolution but, by detecting both edges of the pulse, I get 40 ticks per wheel revolution.  With wheels around 7cm diameter, the distance travelled per tick is around 5mm.  Given the gearbox backlash and likelihood of wheels slipping this is not bad in terms of relative position information. Calculating bearing (yaw angle) means taking the difference between the counts on the left and right sides.  Errors in yaw angle create large errors in location but these should be correctable from data from other sensors such as LIDAR and IMU.  

So far so good except that the encoders give no indication of direction.  Inferring direction from the motor controls is helpful but not sufficient.  For example, when stopping, the motors speeds are set to zero but the robot keeps moving under momentum.

The second use for the sensors is to provide speed information for the PID controllers. For effective control I need reasonably clean sensor data once per iteration of the PID controllers.  This is where the low resolution becomes more of an issue.  The no load speed of the gearbox outputs is 180rpm, or 3 revolutions per second. With the robot up on blocks, the motors accelerate in approximately 50-100ms so ideally should be running the PID controllers at a much faster rate than this, say 10ms.

> Maximum ticks per sample interval = Wheel speed (rev/s) x 'ticks' per second x PID interval
>
> For 10ms sample rate:
> 3 x 40 x 0.01 = 1.2 per PID iteration
> 
> For 50ms sample rate:
> 3 x 40 x 0.05 = 6 per PID iteration

So, even at 50ms, the actual speed is only a fraction of the no-load speed so the tick count is a very small integer (1 to 6) and the quantisation noise makes the PID controller output jerky. Yes, a very technical term.

Both of these issues would be helped by adding a second opto-sensor onto each disk.  As long as that sensor is placed at a non-integer number of slots away from the first sensor I can get quadrature outputs and sense direction.  I can also count the edges from the second channel to get a total of 80 position ticks per revolution.

I ordered two 100 cpr encoders that were supposed to have quadrature outputs and was disappointed they didn't work at all, not even as single channel.  They're the ones with a metal disk with 100 slots and small sensor with red, blue, black, and yellow wires at around USD$3. I suggest you don't waste your money on them but, if you do figure out how to make one work, I'd be keen to know how. 

That leaves me with plan B: add a second sensor to the existing wheels to double resolution and get direction. 
Like this:

![Figure3][Figure3]

[Figure1]: https://github.com/wirebadger/smart4wd/blob/master/images/encoder_disk.png "Encoder disk"
[Figure2]: https://github.com/wirebadger/smart4wd/blob/master/images/encoder_mounting.png "Encoder Mounting"
[Figure3]: <https://github.com/wirebadger/smart4wd/blob/master/images/encoder disk v3.png> "Offset sensor"


