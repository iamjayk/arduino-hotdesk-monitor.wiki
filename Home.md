## What is IoT ❓ 
A Simple Wikipedia definition is:
The Internet of things (IoT) is the inter-networking of physical devices, vehicles (also referred to as "connected devices" and "smart devices"), buildings, and other items—embedded with electronics, software, sensors, actuators, and network connectivity that enable these objects to collect and exchange data.

## What's the deal with "The Desk Monitor" thing❓  What exactly is it❓ 
Well, The Desk Monitoring Device started off as a pilot project to getting started with Internet of Things. I myself built this whole project by connecting dots and following hours and weeks of different tutorials. I couldn't come up with a different name, hence might be ridiculous but it does what it says 🎃  

## Technical Details of the Project and How it Works.
Imagine any Arduino based Projects as building stuff with LEGO. Stacking or connecting different components, shields, sensors is how it works.
### Component Description
An Arduino Nano is a microcontroller with some limited ram/memory n stuff, and can be programmed with arduino sketches using the Arduino IDE.
An Ultrasonic HC-SR04 Sensor is used to Measure Distance / Range, 
basically works like the Submarine's SONAR thing!
An nRF24L01 is a WiFi like Transceiver chip, except for the fact that it can't connect to the wifi by itself. It's only used to Transmit / Receive data from one nRF to another nRF module. 
Basically, remember walkie talkies? somewhat similar to that.

#### Node 1: The Transmitting Node A.K.A The Main Desk Monitor Device
An Arduino Nano connected to an Ultrasonic sensor, and an nRF24L01.
The Arduino Nano is programmed in C, C++ Functions with Ultrasonic Sensor and nRF24L01 Libraries.
This Node works by getting the Ultrasonic sensor's distance measured within a specific range, and thereby processing the range to decide if a Person/Object is present on a desk or the desk is empty. The "Desk statuses" reported from this node are "PRESENT" or "AWAY". The nRF24L01 module then transmits this "Desk Status" to another Node (Node 2) at the receiving end.

#### Node 2: The Receiving Node 
The Receiving Node is made up of an Arduino Nano and an nRF24L01. This node just receives the "Desk Status" and displays it on the Serial/Console Monitor.
The receiving Node is connected to a gateway for further processing and transforming data to be stored to a Database.

#### The Gateway A.K.A our Raspberry Pi 
The Gateway acts as an interpreter. It has the Receiving Node (Node 2) connected to one of it's USB ports.
A Python program interprets this receiver's data through Serial/Console and further makes connection and stores the "Desk Data" to Google Firebase (No-SQL Database).

#### The No-SQL Database: Firebase
Google has this awesome Firebase service, about which you can google n read ... 
Anyway, it stores data in JSON format.
The Gateway A.K.A Raspberry Pi sends the Desk Data such as "Time-stamp" & the "Desk Status" in real-time.

#### Finally, Our Awesome Front-End Dashboard
This is one of my greatest creations ... maybe .... Anyway, this Dashboard is Programmed in HTML5, CSS3, JavaScript (jQuery), and Bootstrap.
The Front-end Dashboard displays the "No of Devices (Desk Monitors) Connected", "Time-stamp", and "The Desk Status". This Dashboard Data is updated in real-time by getting continuous data through Firebase.

### Component Pin-outs and Connections





