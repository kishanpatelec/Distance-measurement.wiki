Welcome to the Distance-measurement wiki!
In this project interfacing of ultrasonic sensor with FPGA first we need to understand the working of ultrasonic sensor HC-SR04. This device is basically send the ultrasonic wave and whenever any object comes in its way it will be reflected back and received. 

The device contains 4 pins
Trigger :
When trigger pin is HIGH for the 10us, the sensor will transmit the ultrasonic wave.
 
Echo : 
This pin is gives the information about the distance. After triggering the sensor whenever this pin is HIGH means the ultrasonic wave has been received by sensor. The duration for which echo is HIGH, is time taken by the ultrasonic wave to travel twice of the distance between sensor and object.
    
VCC : Sensor required 5V to operate. 
GND : ground pin 

https://www.google.com/imgres?imgurl=https%3A%2F%2Fcdn2.bjultrasonic.com%2Fwp-content%2Fuploads%2F2017%2F04%2FUltrasonic-Sensors.jpg&imgrefurl=https%3A%2F%2Fwww.bjultrasonic.com%2Fhow-do-ultrasonic-sensors-work%2F&docid=w7XoDz5k2ZrNRM&tbnid=3bxZg62fArkqGM%3A&vet=10ahUKEwiFg6e25r3hAhVTFHIKHeszD0YQMwhEKAAwAA..i&w=700&h=319&bih=625&biw=1366&q=ultrasonic%20sensor%20working&ved=0ahUKEwiFg6e25r3hAhVTFHIKHeszD0YQMwhEKAAwAA&iact=mrc&uact=8

https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwiL2ofU5r3hAhXkX3wKHY0IDqoQjRx6BAgBEAU&url=http%3A%2F%2Fcircuitstoday.com%2Fwp-content%2Fuploads%2F2012%2F12%2F&psig=AOvVaw0NYdEokdDsAZVtZ1U0LTFY&ust=1554720256955996

