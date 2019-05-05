## Circuit Diagram:
![index](https://user-images.githubusercontent.com/46931592/56868838-8e8d6780-6a15-11e9-80f1-b85795280353.jpeg)

## 3d Model:
![full3d(1)](https://user-images.githubusercontent.com/46931592/56868829-79b0d400-6a15-11e9-8ce1-403086a1c906.JPG)
  
## Flowchart:
![full system flow chart](https://user-images.githubusercontent.com/46931592/56868832-7cabc480-6a15-11e9-9d43-70a6b800a240.jpg)
 

##Program:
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



