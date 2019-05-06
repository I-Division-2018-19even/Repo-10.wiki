## Box and Switch System

## Fabrication Plan

|Part|Ready Made or Hand Made| Type of material|Fabrication process|Time needed | 
|-|-|-|-|-| 
|Arduino mega|Ready made|-|-||
|Bread board|Ready made|-|-||
|Box|Hand made|Foam sheet | Cutting to required shape|150 minutes|
|Top face|Hand made|Acrylic sheet|Laser Cutting|50 minutes|
|Switches| Ready made |-|-| |
|IC 7805|Ready made||||

## Interaction aspects details

|        | Subsystem 1 | 
|--------|------------| 
Energy interaction |  0| 
Data interaction|  1|
Material interaction| 0| 
Spacial interaction |1  | 

## Explanation:
Box - switch system and Sensing system (Data) : Box - switch system receives information about the state of the switch from sensing system

Box - switch system and Sensing system (Spatial) : Both the systems are connected to each other electrically.

## Program:


#include <Servo.h>

Servo myservo;
Servo mservo;


int pos = 0;
int po=0;

void setup() {
  myservo.attach(7); 
   mservo.attach(12);
   pinMode(8,INPUT);
   pinMode(9,INPUT);
   pinMode(10,INPUT);
   pinMode(11,INPUT);
   pinMode(28,OUTPUT);
}

void loop() {
  int a=digitalRead(8);
  int b=digitalRead(9);
  int c=digitalRead(10);
  int d=digitalRead(11);
  
  
  if(a==1){
    digitalWrite(28,HIGH);
        
    
    for (po=0;po<=10;po+=1) 
  {  
    myservo.write(po);
    delay(5);
  }
  delay(1000);

  for (pos=105;pos<=135;pos+=15) 
  {  
    mservo.write(pos);
    delay(1);
    tone(26,500,500);
  
  }
  delay(1000);

  for(pos=135;pos>=105;pos-=1)
  {
    mservo.write(pos);
    delay(5);
  }
  delay(1000);
  
 for(po=10;po>=0;po-=1)
  {
    myservo.write(po);
    delay(5);
  }
  delay(1000);                  
  } 
  if(a==0){
    digitalWrite(28,LOW); 
  }

  if(b==1){
    digitalWrite(28,HIGH);
    for (po=0;po<=29;po+=1) 
  {  
    myservo.write(po);
    delay(5);
  }
  delay(1000);

   for (pos=105;pos<=135;pos+=15) 
  {  
    mservo.write(pos);
    delay(1);
    tone(26,5000,1500);
  delay(1500);
  }
  delay(1000);

  for(pos=135;pos>=105;pos-=1)
  {
    mservo.write(pos);
    delay(5);
  }
  delay(1000);
  
  for(po=29;po>=0;po-=1)
  {
    myservo.write(po);
    delay(5);
  }
  delay(1000);                   
  }  
 if(b==0){
    digitalWrite(28,LOW); 
  }
  if(c==1){
    digitalWrite(28,HIGH);
    for (po=0;po<=57;po+=1) 
  {  
    myservo.write(po);
    delay(5);
  }
  delay(1000);

   for (pos=105;pos<=145;pos+=20) 
  {  
    mservo.write(pos);
    delay(1);
    tone(26,10000,1500);
  delay(1500);
  }
  delay(1000);

  for(pos=145;pos>=105;pos-=1)
  {
    mservo.write(pos);
    delay(5);
  }
  delay(1000);
  for(po=57;po>=0;po-=1)
  {
    myservo.write(po);
    delay(5);
  }
  delay(1000);                   
  }  
 if(c==0){
    digitalWrite(28,LOW); 
  }
  if(d==1){
    digitalWrite(28,HIGH);
    for (po=0;po<=75;po+=1) 
  {  
    myservo.write(po);
    delay(5);
  }
  delay(1000);

   for (pos=105;pos<=150;pos+=15) 
  {  
    mservo.write(pos);
    delay(1);
    tone(26,30000,1500);
  delay(1500);
  }
  delay(1000);

  for(pos=150;pos>=105;pos-=1)
  {
    mservo.write(pos);
    delay(5);
  }
  delay(1000);
  for(po=75;po>=0;po-=1)
  {
    myservo.write(po);
    delay(5);
  }
  delay(1000);                   
  }  
   if(d==0){
    digitalWrite(28,LOW); 
  }
  }

## Built subsystem 2 photo:
![nnnn](https://user-images.githubusercontent.com/46931592/57195683-05c17f00-6f73-11e9-80f5-4b3217698905.jpg)
