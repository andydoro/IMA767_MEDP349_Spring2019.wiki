```cpp

//led pin variables

  int ledPins[] = {2,3,4,5,6,7};

void setup() {
  // put your setup code here, to run once:
  
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
}

void loop() 
{
oneOnAtATime(); 

}

void oneOnAtATime(){
  int delayTime = 200; //the time (in milliseconds) to pause between LEDs
                      
  
  for(int i = 0; i <= 5; i++){
    int offLED = i - 1;                   //one thing i had trouble figuring out at first was why i had to use 5 where there were 6 LED pins being used
    (i == 0) {         
      offLED = 5;        
    }                   
    digitalWrite(ledPins[i], HIGH);     //turn on LED #i
    digitalWrite(ledPins[offLED], LOW); //turn off the LED we turned on last time
    delay(delayTime);
  }
}
```  

Link to video –
https://drive.google.com/file/d/1Kwcs_nOXg1SNBOWHbx_icJo2f8L0Xfhr/view?usp=sharing



