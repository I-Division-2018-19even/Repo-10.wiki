## Clustering of Sub-Systems
 
![sub systems](https://user-images.githubusercontent.com/46927877/52946722-c1263e80-339a-11e9-95e0-f10b169d6149.jpeg)

![legends](https://user-images.githubusercontent.com/46927877/52947122-d8b1f700-339b-11e9-946a-9aaa25458efe.JPG)

## List of Sub-systems

* Switching ON system
* Sensing system
* Switching OFF system
* Reminder system

## Functional Tree vs Component Hierarchy

### Functional tree

![function tree](https://user-images.githubusercontent.com/46927877/52931093-13eb0080-3371-11e9-80d7-f8e42f74ae13.JPG)

### Component Hierarchy

![component](https://user-images.githubusercontent.com/46927877/52934480-93320180-337c-11e9-9376-7cbb3c595ce3.JPG)

## Interaction between Sub-System

### Switching ON system

|Switching ON system | |Sensing system|Switching OFF system|Reminder system|
|-|-|-|-|-|
||Energy Interaction|0|0|0|
||Data Interaction|1|0|1|
||Material Interaction|0|0|0|
||Spatial Interaction|1|1|1|

#### Explanation:
Switching on and sensing system (Data) : Position determination gets the information about the position of the switch from switching on system.

Switching on and reminder system (Data) : Reminder system gets the command to start the timer.

Switching on system is always in contact with all other systems.

### Sensing system

|Sensing system | |Switching ON system|Switching OFF system|Reminder system|
|-|-|-|-|-|
||Energy Interaction|0|1|0|
||Data Interaction|1|0|0|
||Material Interaction|0|0|0|
||Spatial Interaction|1|1|0|

#### Explanation:
Sensing and switching off system (Energy) : Energy is transferred to turn off the switch.

Sensing and switching on system (Data): Position determination gets the information about the position of the switch from switching on system.

Sensing system and switching on system (Spatial) : Both the systems are connected physically.

Sensing system and switching off system (Spatial) : Both the systems are connected to each other.

### Switching OFF system

|Switching OFF system ||Switching ON system |Sensing system|Reminder system|
|-|-|-|-|-|
||Energy Interaction|0|1|0|
||Data Interaction|0|0|0|
||Material Interaction|0|0|0|
||Spatial Interaction|1|1|0|

#### Explanation:
Switching OFF system and sensing system (Energy): Energy is transferred from position determination system to turn off the switch.

Switching OFF system and switching on system (spatial) : Both systems are connected with each other.

Switching OFF system and sensing system (spatial) : Both the systems are in contact with each other.


### Reminder system

|Reminder system | |Switching ON system|sensing system|Switching OFF system|
|-|-|-|-|-|
||Energy Interaction|0|0|0|
||Data Interaction|1|0|0|
||Material Interaction|0|0|0|
||Spatial Interaction|1|0|0|

#### Explanation:

Reminder system and switching on system (Data): Reminder system gets the command to start the timer.

Reminder system and switching on system (Spatial) : Both the systems are connected physically.