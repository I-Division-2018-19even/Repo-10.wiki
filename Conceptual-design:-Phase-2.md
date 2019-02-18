# Conceptual Design: Phase 2

## Objectives in order of priority

1. Interactive and entertaining 
2. Aesthetically pleasing
3. Safety
4. Portable
5. Compatibility

## Weight-age to Objectives
| Objectives | Weight-age |
|------------|------------|
Interactive and entertaining | 9 |
Aesthetically pleasing | 8 |
Safety | 8 |
Portable | 6 |
Compatibility | 4 |

## PUGH Chart
Objectives | Weightage | Design 1 | Design 2 | Design 3 | Design 4 |
-----------|-----------| ---------|----------| --------- | ------- |
Interactive and Entertaining | 9 | - | Datum | 0 | 0 |
Safety | 8 | ++ | Datum | 0 | + |
Aesthetically pleasing |8| 0 | Datum | + | - |
Portable | 6 | - | Datum | 0 | -- |
Compatibility | 4| 0 | Datum | 0 | 0 |
| + Score | | 16 | 0 | 8 | 8 | 
| - Score | | 10 | 0 | 0 | 20 |
 | Total | | 6 | 0 | 8 | -12 |

## Justification

|Design | Objectives | Score | Justification |
|-------|------------|-------|---------------|
|       | Interactive and entertaining | - | there is less entertainment compared to datum |
|       | Safety | ++ | It has better safety because the turning off mechanism is internal |
|   1   | Aesthetically pleasing | 0 | They have almost similar appearances |
|       | Portable | - | As it has a gear mechanism it weighs more |
|       | Compatibility | 0 | The same mechanism applies to both designs |
|        |               |   |                                           |
|       | Interactive and entertaining | datum | |
|       | Safety | datum | |
|   2   | Aesthetically pleasing | datum |  |
|       | Portable | datum | |
|       | Compatibility | datum | |
|       |               |   |  |
|       | Interactive and entertaining |0| t is similar to datum |
|       | Safety |0 | It has a neutral safety factor |
|   3   | Aesthetically pleasing | + | It looks better compared to the datum due to its arm |
|       | Portable | 0 | It has almost same weight as the datum |
|       | Compatibility | 0 | It works on the same mechanism|
|       |               |   |  |
|       | Interactive and entertaining |0|t is similar to datum |
|       | Safety | +| It is better in safety due to the type of arm being used|
|   4   | Aesthetically pleasing | -| It has structure which isn't much appealing |
|       | Portable | -- | it has a huge build which make it difficult to move around |
|       | Compatibility | 0 | It works on the same mechanism |

## Selected Design

As per score of PUGH chart selected design is design no. 3

## Clustering of Sub-Systems
 
![sub systems](https://user-images.githubusercontent.com/46927877/52934380-43ebd100-337c-11e9-8ffb-9c9efaf70b64.jpeg)

![legends](https://user-images.githubusercontent.com/46927877/52875572-a4abbb80-317a-11e9-8da1-9ee4034eecaf.JPG)

## List of Sub-systems

* Switching ON system
* Position determination system
* Switching OFF system
* Reminder system

## Functional Tree vs Component Hierarchy

### Functional tree

![function tree](https://user-images.githubusercontent.com/46927877/52931093-13eb0080-3371-11e9-80d7-f8e42f74ae13.JPG)

### Component Hierarchy

![component](https://user-images.githubusercontent.com/46927877/52934480-93320180-337c-11e9-9376-7cbb3c595ce3.JPG)

## Interaction between Sub-System

### Switching ON system

|Switching ON system | |Position determination system|Switching OFF system|Reminder system|
|-|-|-|-|-|
||Energy Interaction|0|0|0|
||Data Interaction|1|0|1|
||Material Interaction|0|0|0|
||Spatial Interaction|1|1|1|

#### Explanation:
Switching on and position determination system (Data) : Position determination gets the information about the position of the switch from switching on system.

Switching on and reminder system (Data) : Reminder system gets the command to start the timer.

Switching on system is always in contact with all other systems.

### Position determination system

|Position determination system | |Switching ON system|Switching OFF system|Reminder system|
|-|-|-|-|-|
||Energy Interaction|0|1|0|
||Data Interaction|1|0|0|
||Material Interaction|0|0|0|
||Spatial Interaction|1|1|0|

#### Explanation:
Position determination system and switching off system (Energy) : Energy is transferred to turn off the switch.

Position determination system and switching on system (Data): Position determination gets the information about the position of the switch from switching on system.

Position determination system and switching on system (Spatial) : Both the systems are connected physically.

Position determination system and switching off system (Spatial) : Both the systems are connected to each other.

### Switching OFF system

|Switching OFF system ||Switching ON system |Position determination system|Reminder system|
|-|-|-|-|-|
||Energy Interaction|0|1|0|
||Data Interaction|0|0|0|
||Material Interaction|0|0|0|
||Spatial Interaction|1|1|0|

#### Explanation:
Switching OFF system and position determination system (Energy): Energy is transferred from position determination system to turn off the switch.

Switching OFF system and switching on system (spatial) : Both systems are connected with each other.

Switching OFF system and position determination system (spatial) : Both the systems are in contact with each other.


### Reminder system

|Reminder system | |Switching ON system|Position determination system|Switching OFF system|
|-|-|-|-|-|
||Energy Interaction|0|0|0|
||Data Interaction|1|0|0|
||Material Interaction|0|0|0|
||Spatial Interaction|1|0|0|

#### Explanation:

Reminder system and switching on system (Data): Reminder system gets the command to start the timer.

Reminder system and switching on system (Spatial) : Both the systems are connected physically.



