Although the Myo Armband can be used seamlessly with the MyoHMI Application, chances are that some users may not find the Armband suitable to their needs. Perhaps you find the Armband to be low-performing, expensive, or simply hard to find especially after it has been discontinued. This page will help users connect their own Myo device to the MyoHMI app, so that anyone can explore the benefits of MyoHMI.

## Table of Contents  
[Prerequisites](#Prerequisites)  
[The Myoware Sensor](#the-myoware-sensor)  
[Hardware Configuration](#hardware-configuration)  
[Uploading to an Arduino device](#uploading-to-an-arduino-device)  

## Prerequisites
You will need the following:
* A microcontroller with an Analog-to-Digital Converter. Most microcontrollers such as the [Arduino Uno](https://store-usa.arduino.cc/products/arduino-uno-rev3) should have this.
* If your microcontroller does not have it built-in already, a Bluetooth-Low-Energy (BLE) module such as the [HM-10](https://www.amazon.com/DSD-TECH-Bluetooth-iBeacon-Arduino/dp/B06WGZB2N4).
* An IDE such as [Arduino](https://www.arduino.cc/en/software) installed on your computer.

## The Myoware Sensor
The Myoware Sensor is a low-cost, single-channel EMG device which can be used to send user-collected EMG data to a microcontroller.
<p align="center"><img width="400" alt="image" src="https://user-images.githubusercontent.com/52586334/183132187-1b16da90-bb1c-4b59-9f09-c239e1c558c4.jpg"><img width="400" alt="image" src="https://user-images.githubusercontent.com/52586334/183132272-461c1d07-9ee0-4c74-9558-9c456cb6f778.png"></p>

The Myoware Sensor collects this data via 3 snap-on surface electrodes applied on the user's skin. The user can apply these electrodes by peeling of the paper backing to reveal the adhesive surface. The two electrodes mounted directly on the sensor should be applied to the target muscle group. Meanwhile, the third electrode connected by wire should be placed on tissue away from the target muscle. Make sure that the skin is free of hair, dirt, etc. before applying the electrodes.

<img width="925" alt="image" src="https://user-images.githubusercontent.com/52586334/183220978-0f2d6b0b-d999-4824-a181-9f2fc24c9565.png">

## Hardware Configuration
To make your own EMG device using an Arduino microcontroller, make the connections listed below:
* HM-10 RXD to 2kΩ to Arduino GND.
* HM-10 RXD to 1kΩ to Arduino TXD (Digital Pin 1).
* HM-10 VCC to Arduino 5V.
* HM-10 GND to Arduino GND.

<p align="center"><img width="523" alt="image" src="https://user-images.githubusercontent.com/52586334/182060072-3c4280b0-247a-452f-bf66-5feebc26853a.png"></p>

Duplicate the following connections N times if using N Myoware Sensors:
* Myoware Sensor '+' to Arduino 5V
* Myoware Sensor '-' to Arduino GND
* Myoware Sensor RAW to Arduino A[N-1]

The maximum number of sensors that can be read by the microcontroller depends on which model of Arduino is used. For the Arduino Uno, up to 6 sensors can be read as 6 Analog pins are available.


## Uploading to an Arduino device

1. Open the Arduino Code [MyoRead.ino](https://github.com/sfsu-icelab/Mobile_MyoHMI_App/blob/main/MyoRead.ino) in the Arduino IDE

2. Click Sketch > Upload

3. The attached code reads from 4 sensors. If more sensors are needed, add the following lines of code to lines 36 and 41, respectively:  
`int8_t sensorValue[N-1] = analogRead(A[N-1])-500;`  
&  
`Serial.write(sensorValue[N-1]);`  
for every Nth sensor needed.