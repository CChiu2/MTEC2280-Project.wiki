void setup()  { 
  // declare pin 11,12,13 to be outputs:
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(13, OUTPUT);
} 

void loop(){{
   digitalWrite(13, HIGH); 
delay(2500); 
   digitalWrite(13, LOW); 
delay(0);}
   digitalWrite(12, HIGH); 
delay(2500);
   digitalWrite(12, LOW); 
delay(0);
   digitalWrite(11, HIGH); 
delay(2500);     
   digitalWrite(11, LOW); 
delay(0);
}