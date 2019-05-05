## Clustering of Sub-Systems
 
![subsytems](https://user-images.githubusercontent.com/46927877/57198801-d459ab00-6f94-11e9-870e-98dbfc29e51e.JPG)

## List of Sub-systems

* Sensing system
* Box - switch system

## Functional Tree vs Component Hierarchy

### Functional tree

![function tree](https://user-images.githubusercontent.com/46927877/57198291-a6716800-6f8e-11e9-8ea8-8ab8746466f9.JPG)

### Component Hierarchy

![component](https://user-images.githubusercontent.com/46927877/57198896-015a8d80-6f96-11e9-8b64-d1ea29757a7b.JPG)

## Interaction between Sub-System

### Sensing system

|Sensing system | |Box - switch system|
|-|-|-|
||Energy Interaction|0|
||Data Interaction|1|
||Material Interaction|0|
||Spatial Interaction|1|

#### Explanation:

Sensing system and Box - switch system (Data) : Sensing system gives the information about the state of switch.

Sensing system and Box - switch system (Spatial) : Both the systems are connected to each other electrically. 

### Box - switch system

|Box - switch system | |Sensing system|
|-|-|-|
||Energy Interaction|0|
||Data Interaction|1|
||Material Interaction|0|
||Spatial Interaction|1|

#### Explanation:

Box - switch system and Sensing system (Data) : Box - switch system receives information about the state of the switch from sensing system

Box - switch system and Sensing system (Spatial) : Both the systems are connected to each other electrically.




