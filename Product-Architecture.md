## Clustering of Sub-Systems
 
![subsytems](https://user-images.githubusercontent.com/46927877/53067347-d665af00-34f9-11e9-81b0-a774ed7806a5.JPG)

## List of Sub-systems

* Sensing - reminder system
* Box - switch system

## Functional Tree vs Component Hierarchy

### Functional tree

![function tree](https://user-images.githubusercontent.com/46927877/52931093-13eb0080-3371-11e9-80d7-f8e42f74ae13.JPG)

### Component Hierarchy

![component](https://user-images.githubusercontent.com/46927877/52934480-93320180-337c-11e9-9376-7cbb3c595ce3.JPG)

## Interaction between Sub-System

### Sensing - Reminder system

|Sensing - Reminder system | |Box - switch system|
|-|-|-|
||Energy Interaction|0|
||Data Interaction|1|
||Material Interaction|0|
||Spatial Interaction|1|

#### Explanation:

Sensing - reminder system and Box - switch system (Data) : Sensing system gives the information about the state of switch.

Sensing - reminder system and Box - switch system (Spatial) : Both the systems are connected to each other electrically. 

### Box - switch system

|Box - switch system | |Sensing - reminder system|
|-|-|-|
||Energy Interaction|0|
||Data Interaction|1|
||Material Interaction|0|
||Spatial Interaction|1|

#### Explanation:

Box - switch system and Sensing - reminder system (Data) : Box - switch system receives information about the state of the switch from sensing - reminder system

Box - switch system and Sensing - reminder system (Spatial) : Both the systems are connected to each other electrically.




