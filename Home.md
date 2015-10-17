Welcome to the MyMultiwii wiki!

This is a "private" fork of Multiwii 2.4. 

(My) Hardware:

* Flydu Ultra
* UltraESC
* LidarLite V1.0
* ADNS3080 (OptFlow)
* MB1232 (I2C Sonar)

Notes:

* OptFlow and Lidar have their own checker box
* OptFlow uses SPI. You can either use the ISP header or the SPI pins on MegaBoards (if available). The code is ported to Multiwii 2.4 from the code contributed by AlexMos. He makes use of FastSPI which allows to use any free pins for SPI communication. This didn't worked for me at all. Hence the ISP-Header solution.
* OptFlow only works if Roll, Pitch and Yaw are neutral. Thus, make sure that your drone is properly trimmed.
* OptFlow needs light! and works properly up to 5m.
* OptFlow makes use of the VEL-PID (actually only P and I). Good values are P<=5 and I<= 0.020.   
* The I2C interface of the LidarLite sensoris not working properly. The sensor often freezes and needs to be resetted, etc.
* I opt for the PWM version. This solution is based on the generic sonar code (by jaysonragasa) that can be found in the Multiwii forum. You do need two free pins.
* AltHold makes use of its own PID control loop but uses the standard AltHold PIDs. So be careful when using both modes (Baro & (Lidar|Sonar).
* Circle Mode (inspired by the APM flight mode) will yaw the drone at a given speed while holding alt and pos to support panoramic photo shoots

Feature for the upcoming release:

* Autostart (ARDrone style)
* enhanced Circle mode
* NeoPixel Support

