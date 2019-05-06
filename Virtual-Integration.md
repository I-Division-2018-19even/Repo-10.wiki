### Image
![final](https://user-images.githubusercontent.com/46931592/57195683-05c17f00-6f73-11e9-80f5-4b3217698905.jpg)

## 3d Model:
![full3d(1)](https://user-images.githubusercontent.com/46931592/56868829-79b0d400-6a15-11e9-8ce1-403086a1c906.JPG)

## Circuit Diagram:
![index](https://user-images.githubusercontent.com/46931592/56868838-8e8d6780-6a15-11e9-80f1-b85795280353.jpeg)


  
## Flowchart:
![full system flow chart](https://user-images.githubusercontent.com/46931592/56868832-7cabc480-6a15-11e9-9d43-70a6b800a240.jpg)
 

1. ##Program:
1. #include <Servo.h>

1. Servo myservo;
1. Servo mservo;


1. int pos = 0;
1. int po=0;

1. void setup() {
1.   myservo.attach(7); 
1.    mservo.attach(12);
1.    pinMode(8,INPUT);
1.    pinMode(9,INPUT);
1.    pinMode(10,INPUT);
1.    pinMode(11,INPUT);
1.    pinMode(28,OUTPUT);
1. }

1. void loop() {
1.   int a=digitalRead(8);
1.   int b=digitalRead(9);
1.   int c=digitalRead(10);
1.   int d=digitalRead(11);
1.   
1.   
1.   if(a==1){
1.     digitalWrite(28,HIGH);
1.         
1.     
1.     for (po=0;po<=10;po+=1) 
1.   {  
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);

1.   for (pos=105;pos<=135;pos+=15) 
1.   {  
1.     mservo.write(pos);
1.     delay(1);
1.     tone(26,500,500);
1.   
1.   }
1.   delay(1000);

1.   for(pos=135;pos>=105;pos-=1)
1.   {
1.     mservo.write(pos);
1.     delay(5);
1.   }
1.   delay(1000);
1.   
1.  for(po=10;po>=0;po-=1)
1.   {
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);                  
1.   } 
1.   if(a==0){
1.     digitalWrite(28,LOW); 
1.   }

1.   if(b==1){
1.     digitalWrite(28,HIGH);
1.     for (po=0;po<=29;po+=1) 
1.   {  
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);

1.    for (pos=105;pos<=135;pos+=15) 
1.   {  
1.     mservo.write(pos);
1.     delay(1);
1.     tone(26,5000,1500);
1.   delay(1500);
1.   }
1.   delay(1000);

1.   for(pos=135;pos>=105;pos-=1)
1.   {
1.     mservo.write(pos);
1.     delay(5);
1.   }
1.   delay(1000);
1.   
1.   for(po=29;po>=0;po-=1)
1.   {
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);                   
1.   }  
1.  if(b==0){
1.     digitalWrite(28,LOW); 
1.   }
1.   if(c==1){
1.     digitalWrite(28,HIGH);
1.     for (po=0;po<=57;po+=1) 
1.   {  
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);

1.    for (pos=105;pos<=145;pos+=20) 
1.   {  
1.     mservo.write(pos);
1.     delay(1);
1.     tone(26,10000,1500);
1.   delay(1500);
1.   }
1.   delay(1000);

1.   for(pos=145;pos>=105;pos-=1)
1.   {
1.     mservo.write(pos);
1.     delay(5);
1.   }
1.   delay(1000);
1.   for(po=57;po>=0;po-=1)
1.   {
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);                   
1.   }  
1.  if(c==0){
1.     digitalWrite(28,LOW); 
1.   }
1.   if(d==1){
1.     digitalWrite(28,HIGH);
1.     for (po=0;po<=75;po+=1) 
1.   {  
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);

1.    for (pos=105;pos<=150;pos+=15) 
1.   {  
1.     mservo.write(pos);
1.     delay(1);
1.     tone(26,30000,1500);
1.   delay(1500);
1.   }
1.   delay(1000);

1.   for(pos=150;pos>=105;pos-=1)
1.   {
1.     mservo.write(pos);
1.     delay(5);
1.   }
1.   delay(1000);
1.   for(po=75;po>=0;po-=1)
1.   {
1.     myservo.write(po);
1.     delay(5);
1.   }
1.   delay(1000);                   
1.   }  
1.    if(d==0){
1.     digitalWrite(28,LOW); 
1.   }
1.   }



