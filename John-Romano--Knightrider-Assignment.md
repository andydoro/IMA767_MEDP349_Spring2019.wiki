
```cpp
int ledPins[] = {2, 3, 4, 5, 6, 7}; //An array to hold the pin each LED is connected to

void setup()
{

  //Set each pin connected to an LED to output mode (pulling high (on) or low (off)
  for (int i = 0; i < 8; i++) {       //this is a loop and will repeat eight times
    pinMode(ledPins[i], OUTPUT); //we use this to set each LED pin to output
  }                                   //the code this replaces is below
}

void loop()
{
  oneAfterAnotherNoLoop(); 
 
}

void oneAfterAnotherNoLoop() {
  int delayTime = 100; 
  
  digitalWrite(ledPins[0], HIGH);  //Turns on LED #0 (connected to pin 2 )
  delay(delayTime);                
  digitalWrite(ledPins[1], HIGH);  //Turns on LED #1 (connected to pin 3 )
  delay(delayTime);                
  digitalWrite(ledPins[2], HIGH);  //Turns on LED #2 (connected to pin 4 )
  delay(delayTime);                
  digitalWrite(ledPins[3], HIGH);  //Turns on LED #3 (connected to pin 5 )
  delay(delayTime);                
  digitalWrite(ledPins[4], HIGH);  //Turns on LED #4 (connected to pin 6 )
  delay(delayTime);                
  digitalWrite(ledPins[5], HIGH);  //Turns on LED #5 (connected to pin 7 )
  delay(delayTime);                

  //Turns Each LED Off
  digitalWrite(ledPins[5], LOW);  //Turns on LED #2 (connected to pin 7 )
  delay(delayTime);                
  digitalWrite(ledPins[4], LOW);  //Turns on LED #3 (connected to pin 6 )
  delay(delayTime);                
  digitalWrite(ledPins[3], LOW);  //Turns on LED #4 (connected to pin 5 )
  delay(delayTime);                
  digitalWrite(ledPins[2], LOW);  //Turns on LED #5 (connected to pin 4 )
  delay(delayTime);                
  digitalWrite(ledPins[1], LOW);  //Turns on LED #6 (connected to pin 3 )
  delay(delayTime);                
  digitalWrite(ledPins[0], LOW);  //Turns on LED #7 (connected to pin 2 )
  delay(delayTime);               
}

void oneAfterAnotherLoop() {
  int delayTime = 100;
  
  //Turn Each LED on one after another
  for (int i = 0; i <= 7; i++) {
    digitalWrite(ledPins[i], HIGH);  
    delay(delayTime);                
  }                                  

  //Turn Each LED off one after another
  for (int i = 7; i >= 0; i--) { 
    digitalWrite(ledPins[i], LOW);  
    delay(delayTime);                
  }                                  

}

void oneOnAtATime() {
  int delayTime = 100; 

  for (int i = 0; i <= 7; i++) {
    int offLED = i - 1; 
    if (i == 0) {        
      offLED = 7;        
    }                    

    digitalWrite(ledPins[i], HIGH);     
    digitalWrite(ledPins[offLED], LOW); 
    delay(delayTime);
  }
}

void inAndOut() {
  int delayTime = 100;

  //runs the LEDs out from the middle
  for (int i = 0; i <= 3; i++) {
    int offLED = i - 1;  
    if (i == 0) {        
      offLED = 3;        
    }                   

    int onLED1 = 3 - i;       
    
    int onLED2 = 4 + i;       
    
    int offLED1 = 3 - offLED; 
    int offLED2 = 4 + offLED; 

    digitalWrite(ledPins[onLED1], HIGH);
    digitalWrite(ledPins[onLED2], HIGH);
    digitalWrite(ledPins[offLED1], LOW);
    digitalWrite(ledPins[offLED2], LOW);
    delay(delayTime);
  }

  //runs the LEDs into the middle
  for (int i = 3; i >= 0; i--) {
    int offLED = i + 1;  
    if (i == 3) {        
      offLED = 0;       
    }                    

    int onLED1 = 3 - i;       
   
    int onLED2 = 4 + i;       
   
    int offLED1 = 3 - offLED; 
    int offLED2 = 4 + offLED; 

    digitalWrite(ledPins[onLED1], HIGH);
    digitalWrite(ledPins[onLED2], HIGH);
    digitalWrite(ledPins[offLED1], LOW);
    digitalWrite(ledPins[offLED2], LOW);
    delay(delayTime);
  }
}
```
[Knight Rider Effect Video](https://www.youtube.com/watch?v=ZzfAmgYKLU8&t=6s)