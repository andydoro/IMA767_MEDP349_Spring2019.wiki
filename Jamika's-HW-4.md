int ledPin1 = 13;      //green led
int ledPin2 = 12;     // yellow led 
int ledPin3 = 11;     //red led
int inPin = 4;   // button 1
int val = 0;    // used for the read value 

int index = -1; //to tell which led is on

void setup() {
 // initialize digital pin 13 as an output.
  pinMode(ledPin1, OUTPUT);
  pinMode(ledPin2, OUTPUT);
  pinMode(ledPin3, OUTPUT);
  pinMode(inPin, INPUT);

}

void loop() {


 val = digitalRead(inPin);
  if(val == 2){ // the button is pushed
    // turn off the LED which is on now
    if(index != -1){ // if index is not the initial value
      switch (index){
        case 0:
          digitalWrite(ledPin1, LOW); // turn the LED off (LOW is the voltage level)
          delay(1000);
          break;
        case 1:
          digitalWrite(ledPin2, LOW);
          delay(1000);
          break;
        case 2:
          digitalWrite(ledPin3, LOW);
          delay(1000);  
          break;
      }
    }

    // turn on the next LED
    index ++;
    index = index % 3;
    switch (index){
      case 0:
        digitalWrite(ledPin1, HIGH); // turn the LED on (HIGH is the voltage level)
        delay(1000);
        break;
      case 1:
        digitalWrite(ledPin2, HIGH);
        delay(1000);
        break;
      case 2:
        digitalWrite(ledPin3, HIGH);
        delay(1000);  
        break;
    }
  }

}