```cpp
 int ledPins[] = {2,3,4,5,6,7,8,9};
                              
                                 
void setup()
{
  
  //Each pin is set to a corresponding output and is set to a high and a low.
  for(int i = 0; i < 8; i++){         //this is a loop and will repeat eight times
      pinMode(ledPins[i],OUTPUT);    
  }                               
 

}
 
 
void loop()                     
{
  oneAfterAnotherNoLoop();   //this will turn on each LED one by one then turn each off

}
 
void oneAfterAnotherNoLoop(){
  int delayTime = 50; 
                       
  digitalWrite(ledPins[3], HIGH); 
  delay(50);                
  digitalWrite(ledPins[4], HIGH); 
  delay(50);               
  digitalWrite(ledPins[5], HIGH);  
  delay(50);               
  digitalWrite(ledPins[6], HIGH); 
  delay(50);               
  digitalWrite(ledPins[7], HIGH);  
  delay(50);                 
 
//Code to turn off LEDS
  digitalWrite(ledPins[7], LOW);  
  delay(50);              
  digitalWrite(ledPins[6], LOW);  
  delay(50);                
  digitalWrite(ledPins[5], LOW); 
  delay(50);              
  digitalWrite(ledPins[4], LOW);  
  delay(50);               
  digitalWrite(ledPins[3], LOW);  
  delay(50);                          
}
```


Link to video: https://vimeo.com/316949985