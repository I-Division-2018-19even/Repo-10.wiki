# Conceptual Design
## Problem Definition:
   *Design an innovative, interactive and entertaining useless machine for the employees in an IT company which should be safe to use and aesthetically pleasing. It should be compatible with both ac mains as well as battery and should be portable. It should not occupy an area more than 2 X 2 feet and the weight of the machine should not exceed 1 kg. It should not cost more than Rs. 4000. It should engage people for around 5 to 10 minutes. The machine should entertain by any form of music, light or fun element. The machine should try to sense that the switch is turned on and indicate it. The machine should also try to turn the switch off. It should remind after every minute of use.*

## Black Box
![Black box](https://user-images.githubusercontent.com/46927877/52682685-44dcc700-2f66-11e9-8ce1-ad27d8003f0d.png)

## Glass Box
![glass box](https://user-images.githubusercontent.com/46927877/52934380-43ebd100-337c-11e9-8ffb-9c9efaf70b64.jpeg)


## User interaction and system behavior

### 1.Switching on
Sr.no|User Actions|System behavior|
|-----|--------|--------|
1.|Turning the switch on|Sense that switch is on | 
  |          | | Indicate that switch is on using lights and sound|

### 2. Determining the position of switch
Sr.no|User Actions|System behavior|
|-----|--------|--------|
|2.||Machine determines the position of the switch|
  |||Moving the hand towards the switch|
### 3. Turning switch off
Sr.no|User Actions|System behavior|
|-----|--------|--------|
3.||Machine turns off the switch|  
  |||If more than one switch is turned on then machine turns off the switches sequentially.|
|||Indicate that switch is off|
### 4. Notifying
Sr.no|User Actions|System behavior|
|-----|--------|--------|
4.||Machine starts the timer|
|||Notifies after every 1 min|


## Function Tree
![function tree](https://user-images.githubusercontent.com/46927877/52931093-13eb0080-3371-11e9-80d7-f8e42f74ae13.JPG)

## Morphological chart

Functions | Mean 1 | Mean 2| Mean 3 | Mean 4 |
---------| -------| ------ |-------- | ------ |
__Storage__  |![](https://user-images.githubusercontent.com/46933228/52646593-095fdf80-2f09-11e9-892c-32458b2f4e6c.jpg)|![](https://user-images.githubusercontent.com/46933228/52645652-2eebe980-2f07-11e9-97cb-9f916bb39380.jpg) |  ![](https://user-images.githubusercontent.com/46933228/52646347-99e9f000-2f08-11e9-983f-e8eb710550e6.jpg) |![](https://user-images.githubusercontent.com/46933228/52646349-9b1b1d00-2f08-11e9-86cf-3c55dc4a559f.jpg) |
__Switch Type__ | toggle switch ![toggle switch](https://cdn.sparkfun.com//assets/parts/2/7/7/7/09276-1.jpg) | push button switch![push button](https://images-na.ssl-images-amazon.com/images/I/219Hg8lpB5L.jpg) | slide switch ![](https://i.ebayimg.com/00/s/NjAwWDYwMA==/z/ROoAAOSwm8VUzM0x/$_35.JPG?set_id=880000500F)| rotary switch ![](https://5.imimg.com/data5/VM/QX/MY-545165/salzer-rotary-switch-500x500.jpg) |
__Sensing and turning off switch__ | Arduino![](https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/520x330/604a3538c15e081937dbfbd20aa60aad/a/0/a000067_featured_1_.jpg) | Node MCU ![](https://images-na.ssl-images-amazon.com/images/I/81U4jvpGnYL._SX522_.jpg)| *** | *** |
Horizontal movement | sliding mechanism![](https://user-images.githubusercontent.com/46933228/52651449-34026600-2f12-11e9-9299-3b8a4e2e6f89.jpg) | Slider crank mechanism![](https://upload.wikimedia.org/wikipedia/en/9/96/Slidercrank_animation.gif) | rack and pinion method ![](https://i.makeagif.com/media/7-27-2016/A6V7mE.gif) | *** |
__Arm__ | simple arm ![](https://user-images.githubusercontent.com/46933228/52651612-7b88f200-2f12-11e9-937d-9c8e4e0dfe51.jpg) | human arm ![](https://user-images.githubusercontent.com/46933228/52651798-d9b5d500-2f12-11e9-8693-b7db169b00fb.jpg) | teddy bear ![](https://user-images.githubusercontent.com/46933228/52651872-ff42de80-2f12-11e9-9823-262e1cd935cd.jpg) | hammer ![](https://user-images.githubusercontent.com/46933228/52651963-2bf6f600-2f13-11e9-81b1-934f55870b4c.jpg) |

### Design 1

![design 1](https://user-images.githubusercontent.com/46927877/52942536-2ecd6d00-3391-11e9-9bc7-951d141a29e4.jpeg)

### Design 2
![d2](https://user-images.githubusercontent.com/46927877/52942540-2ffe9a00-3391-11e9-97d7-802635b4db3a.jpeg)

### Design 3

![d3](https://user-images.githubusercontent.com/46927877/52942551-32f98a80-3391-11e9-8339-46a2fd952091.jpeg)

### Design 4

![d4](https://user-images.githubusercontent.com/46927877/52942561-34c34e00-3391-11e9-8eed-4300f3cba807.jpeg)