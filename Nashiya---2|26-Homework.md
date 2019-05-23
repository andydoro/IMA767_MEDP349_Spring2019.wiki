```cpp
int sensorPin = A1;    // select the input pin for the potentiometer
int ledPin = 13;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor
 
void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(13, OUTPUT);
  pinMode (0, INPUT);
  Serial.begin(9600);
}
 
void loop() {
  Serial.println (A0);
  int potValue = analogRead (A0);
  
  digitalWrite(13, HIGH);
  // stop the program for <sensorValue> milliseconds:
  delay(potValue);
  // turn the ledPin off:
  digitalWrite(13, LOW);
  // stop the program for for <sensorValue> milliseconds:
  delay(potValue);
}
```

A picture of the set up [here](https://drive.google.com/file/d/1jdWPwk_yVGWyZU5ri6jDJNFoJ0etpj1u/view?usp=sharing)

For this assignment on working with user input and arrays for loops, I took inspiration from using the potentiometer to turn an LED on and off too using it to control the speed of blinking of an LED.