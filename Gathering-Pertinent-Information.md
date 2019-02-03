 # Introduction

**What is an useless machine?**

Useless machine is any gadget which has no purpose. It could be an engineering joke or have an recreational aspect without any application.

## Sources
Internet, Online and technical blogs, YouTube videos.

# Existing Solutions

## 1. Fidget Spinning Bot

![fidget spinning bot](https://user-images.githubusercontent.com/46933228/51920365-3f7e6900-240b-11e9-8af8-0dbb8c4fcef5.jpg)                            
Fig.1 Fidget Spinning Bot[1]

### Principle
It has a very simple principle which is to simply move the servo motors back and forward.

This is a simple gadget or robot which spins one's fidget spinner till infinity, preventing one from wasting their time spinning the spinner. This has few simple basic electronic components like motors and arduino and a bit of crafting skills like cutting and drilling. This robot works on simple and basic arduino code and could be useless keeping in mind that the fidget spinner already has no purpose other than spinning.

## 2. Leave Me Alone Box

![Leave me alone box](https://cdn.instructables.com/FRU/F6ZO/G3KYC347/FRUF6ZOG3KYC347.LARGE.jpg?auto=webp)            
Fig.2 Leave me Alone Box[2]

### How does it Work?
Inside the box, there is a geared motor powered by double A batteries and two switches. There is a toggle switch on the top of the box and a micro-switch inside. The switches are positioned to be limit switches for the motorized arm. The toggle causes the motor to reverse, while a micro-switch powers down the circuit when the arm finishes retracting back into the box. When idle, the circuitry is fully powered down. The toggle is reverse direction, and the micro-switch is being held in the off position by the servo arm. By using the common pin and the normally closed pin the micro switch is off when it’s button is being pushed. When a person turns the toggle switch to the forward position, it also provides power to the motor causing it to rotate the arm towards the toggle switch. As the arm moves away from it's off position it releases the micro-switch providing the backup power needed for the motor to retract after the toggle switch is turned off. When the toggle gets switched off it actually reverses the motor’s direction. The arm reverses direction returning towards it's off position. When the arm runs into the micro-switch it stops.

![Leave me alone box internals-1](https://cdn.instructables.com/FY1/2MSE/G3KY0UJ8/FY12MSEG3KY0UJ8.LARGE.jpg?auto=webp&width=600&crop=3:2)                                      
Fig.3(a) Leave me alone box (internal structure)[3]

![Leave me alone box internals-2](https://cdn.instructables.com/FVO/DIOP/G3KYC34M/FVODIOPG3KYC34M.LARGE.jpg?auto=webp&width=600&crop=3:2)                                      
Fig.3(b) Leave me alone box (internal structure)[4]

## Unplugger

![Unplugger](https://i.imgur.com/nYG67DA.gif)                       
Fig.4 Unplugger[5]

This is a machine which unplugs itself from power supply when turned on.

## Ball Balancing Machine

![Ball balancing machine](https://cdn.instructables.com/F5P/3Z01/IHWIPMXP/F5P3Z01IHWIPMXP.LARGE.jpg?auto=webp)        
Fig.5 Ball Balancing Machine[6]

It is a machine which balances a round object like balls on a flat surface. The surface is tilted by servo motors to move a ball based on video feedback using processing and Arduino.

# Components and sub-components used

## 1.  Arduino Mega :
 The Arduino Mega 2560 is a microcontroller board based on the ATmega2560 (datasheet). It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started. 

![](https://images-na.ssl-images-amazon.com/images/I/51Zn%2B1GpmnL.jpg)

Fig.6 Arduino Mega[7]

## 2. IR Sensor : 
An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion. The emitter is simply an IR LED (Light Emitting Diode) and the detector is simply an IR photodiode which is sensitive to IR light of the same wavelength as that emitted by the IR LED. When IR light falls on the photodiode, The resistances and these output voltages, change in proportion to the magnitude of the IR light received. 
   
![](https://images-na.ssl-images-amazon.com/images/I/61gbfMxD%2BrL._SX342_.jpg)

Fig.7 IR sensor[8]

## 3. DC Motor :
 A DC motor is any of a class of rotary electrical machines that converts direct current electrical energy into mechanical energy. The most common types rely on the forces produced by magnetic fields. 
   
![](https://5.imimg.com/data5/KA/HR/MY-8716310/rs-775-7000rpm-12v-dc-motor-500x500.jpeg)

Fig.8 DC Motor[9]

## 4. 2-Channel Relay :
 The Arduino Relay module allows a wide range of microcontroller such as Arduino, AVR ,PIC, ARM with digital outputs to control larger loads and devices like AC or DC Motors, electromagnets, solenoids, and incandescent light bulbs. This module is designed to be integrated with 2 relays that it is capable of control 2 relays. 
     
![](https://core-electronics.com.au/media/catalog/product/cache/1/image/650x650/fe1bcd18654db18f328c2faaaf3c690a/d/e/device17_1000.jpg)

Fig.9 2-Channel Relay[10]

## 5. Potentiometer :
 A potentiometer is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider. If only two terminals are used, one end and the wiper, it acts as a variable resistor or rheostat. 
   
![](https://www.taydaelectronics.com/media/catalog/product/cache/1/image/500x500/9df78eab33525d08d6e5fb8d27136e95/A/-/A-1937.jpg.jpg)

Fig.10 Potentiometer[11]

## 6. Breadboard :
 A breadboard is a solderless device for temporary prototype with electronics and test circuit designs. Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate. The breadboard has strips of metal underneath the board and connect the holes on the top of the board. 
 
![](https://www.norwegiancreations.com/wp-content/uploads/2017/05/bread_expl.jpg)

Fig.11 Breadboard[12]

## 7. Servo Motor :
 A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration. It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors. 
 
![](https://content.solarbotics.com/products/photos/7f654958712313246f3e29a35278d71c/lrg/25500-dscn3970.JPG)

Fig.12 Servo Motor[13]

## 8. Stepper Motor :
 Stepper motors are DC motors that move in discrete steps. They have multiple coils that are organized in groups called "phases". By energizing each phase in sequence, the motor will rotate, one step at a time. 

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTb4nJY1l1nA7A64Y5Xy_ISRHWqDcl8lnv56E6_o3Z24pQtxxvG)

Fig.13 Stepper Motor[14]

# DIY Projects

##  1. Interactive LED Coffee Table

This unique LED coffee table can create beautiful atmosphere 
It is controlled via a custom-made Android application, so we can easily change the reactive color, or the background color, and we can even adjust the brightness.
https://creativityhero.com/diy-projects/diy-interactive-led-coffee-table/

![Coffee table](https://creativityhero.com/wp-content/uploads/2018/01/DIY-Interactive-LED-Coffee-Table-Photo-Featured-2.jpg)

Fig.14 Interactive coffee table[15]

Here are the materials used:
•	MDF board (your local hardware store)
•	Pine board (your local hardware store)
•	Glass top (your local hardware store)
•	Arduino Mega Board
•	Bluetooth Module
•	Addressable LED Strip Light WS2812B
•	Infrared proximity sensors
•	Wood glue
•	Wood filler
•	Masking tape
•	Oil based paint
•	Rosewood stain

Types of tools used:

•	Circular saw
•	Random orbit sander
•	Cordless drill
•	90 degree angle clamps
•	Band clamp
•	F-clamps
•	Paint roller kit
•	Pocket hole jig
•	Soldering iron
•	Multimeter
•	Wire strippers
•	Glue gun

## 2. Faraday’s Guitar

You can make an amateur guitar with a copper string and magnet
 
![Faraday's Guitar](https://electronicsforu.com/wp-contents/uploads/2016/03/8Z6_Fig-1.jpg)

Fig.15 Faraday's Guitar[16]

![Components](https://electronicsforu.com/wp-contents/uploads/2016/03/Z5A_Fig-2.jpg)

Fig.16 Components[17]

![Parts list](https://electronicsforu.com/wp-contents/uploads/2016/03/F2Z_Parts.jpg)

Fig.17 Parts list[18]

### Working principle

Presented here is an electronic circuit that demonstrates Faraday’s law of electromagnetic induction and gives musical output. The law talks about electromagnetic induction and production of electromotive force (EMF) across a conductor when it is exposed to a varying magnetic field.

## 3. Smart Phone Controlled Arduino Mood Light with Alarm

A Mood Lamp which could change colors based on the time of the day and can also be controlled form the mobile phone.

![Alarm](https://circuitdigest.com/sites/default/files/inlineimages/Smart-Phone-Controlled-Arduino-Mood-Light-with-Alarm.jpg)

Fig.18 Alarm[19]

### Working

The tiny LED’s have an inbuilt driver IC which helps us to control each LED individually and can produce a wide spectrum of colors.

### Materials Required

Enough science we are supposed to be working with electronics, so let’s gather the required components.
	Neo Pixel LEDs
	Arduino
	DS3231 RTC module
	HC-05 Bluetooth Module
	LDR
	100K resistor
	12V Power supply.

## 4. Snake Game on 8x8 Matrix using Arduino

![snake game](https://circuitdigest.com/sites/default/files/inlineimages/snake-game-8x8-matrix-led-display.jpg)

Fig.19 Snake Game[20]

 Components Used:
	Arduino UNO
	8x8 LED Dot Matrix Display
	Shift Register 74HC595
	16x2 LCD
	Potentiometer 1K
	Push Buttons
	Connecting wires
	Bread Board
	Power Supply

### Working Explanation:

This is little complicated game to build. To make this project, we have to use a 8x8 red colour dot matrix display for displaying the snake and its food dot, a LCD for displaying the points or score, 5 push buttons for giving directions and start the game and finally an Arduino UNO for controlling the whole the process.


# Direct Solutions

## 1. Fidget Spinner

A fidget spinner is a toy that consists of a ball bearing in the center of a multi-lobed flat structure made from metal or plastic designed to spin along its axis with little effort.

![Fidget Spinner](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f3/Fidget_spinner_red%2C_cropped.jpg/330px-Fidget_spinner_red%2C_cropped.jpg)

Fig.20 Fidget Spinner[21]

The toy has been promoted as helping people who have trouble focusing or those who fidget to relieve nervous energy, anxiety, or psychological stress. There are claims that a fidget spinner can help calm down people who have anxiety and other neurological disorders like ADHD and autism.

## 2. Rubik's Cube Solver

![Rubik's Cube solver](https://cdn.instructables.com/FOA/F0DV/HWLD2U75/FOAF0DVHWLD2U75.LARGE.jpg?auto=webp&width=933)

Fig.21 Rubik's Cube Solver[22]

### Materials required 

Electronics:

- Arduino UNO R3

- 2 servos (I used Hitec HS-311's)

- wires

- USB cable

Hardware:

- Popsicle sticks

- Wooden skewers

- Thin plywood

- Wooden wheel (skewer must fit inside the hole)

- Hot glue

- Paper towel roll

Software:

- Arduino IDE - (Algorithms in C++)

- Python 2.7+ and Tkinter - (GUI)

- Pyserial 

# Reference

[1] https://user-images.githubusercontent.com/46933228/51920365-3f7e6900-240b-11e9-8af8-0dbb8c4fcef5.jpg

[2] https://cdn.instructables.com/FRU/F6ZO/G3KYC347/FRUF6ZOG3KYC347.LARGE.jpg?auto=webp

[3] https://cdn.instructables.com/FY1/2MSE/G3KY0UJ8/FY12MSEG3KY0UJ8.LARGE.jpg?auto=webp&width=600&crop=3:2

[4] https://cdn.instructables.com/FVO/DIOP/G3KYC34M/FVODIOPG3KYC34M.LARGE.jpg?auto=webp&width=600&crop=3:2

[5] https://i.imgur.com/nYG67DA.gif

[6] https://cdn.instructables.com/F5P/3Z01/IHWIPMXP/F5P3Z01IHWIPMXP.LARGE.jpg?auto=webp

[7] https://images-na.ssl-images-amazon.com/images/I/51Zn%2B1GpmnL.jpg

[8] https://images-na.ssl-images-amazon.com/images/I/61gbfMxD%2BrL._SX342_.jpg

[9] https://5.imimg.com/data5/KA/HR/MY-8716310/rs-775-7000rpm-12v-dc-motor-500x500.jpeg

[10] https://core-electronics.com.au/media/catalog/product/cache/1/image/650x650/fe1bcd18654db18f328c2faaaf3c690a/d/e/device17_1000.jpg

[11] https://www.taydaelectronics.com/media/catalog/product/cache/1/image/500x500/9df78eab33525d08d6e5fb8d27136e95/A/-/A-1937.jpg.jpg

[12] https://www.norwegiancreations.com/wp-content/uploads/2017/05/bread_expl.jpg 

[13] https://content.solarbotics.com/products/photos/7f654958712313246f3e29a35278d71c/lrg/25500-dscn3970.JPG

[14] https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTb4nJY1l1nA7A64Y5Xy_ISRHWqDcl8lnv56E6_o3Z24pQtxxvG 

[15] https://creativityhero.com/wp-content/uploads/2018/01/DIY-Interactive-LED-Coffee-Table-Photo-Featured-2.jpg

[16] https://electronicsforu.com/wp-contents/uploads/2016/03/8Z6_Fig-1.jpg

[17] https://electronicsforu.com/wp-contents/uploads/2016/03/Z5A_Fig-2.jpg

[18] https://electronicsforu.com/wp-contents/uploads/2016/03/F2Z_Parts.jpg

[19] https://circuitdigest.com/sites/default/files/inlineimages/Smart-Phone-Controlled-Arduino-Mood-Light-with-Alarm.jpg

[20] https://circuitdigest.com/sites/default/files/inlineimages/snake-game-8x8-matrix-led-display.jpg

[21] https://upload.wikimedia.org/wikipedia/commons/thumb/f/f3/Fidget_spinner_red%2C_cropped.jpg/330px-Fidget_spinner_red%2C_cropped.jpg

[22] https://cdn.instructables.com/FOA/F0DV/HWLD2U75/FOAF0DVHWLD2U75.LARGE.jpg?auto=webp&width=933 





