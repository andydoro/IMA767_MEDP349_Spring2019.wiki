**Midterm Project** 

Notes:
* Leaning towards using "seashell" ideation for my light sculpture because:
     - cutaway in the shell will allow for undiffused light, and the various papers will soften it
* Will use wood to give shape to the sculpture, and fabric and tissue paper to diffuse the light
* Moving away from wanting to use card stock as this is more difficult to manipulate

Considerations:
1. Project Presentation: How can the project be presented? Thinking of suspending the sculpture. 
2. White or yellow light?


Sketch:

![](https://i.postimg.cc/DZTYSQsY/366126-DF-B78-F-48-F8-BF36-124-DCA876868.jpg)


**Inputs, For Loops, Arrays**

Video [here.](https://www.youtube.com/watch?v=GrpmcNV1li8)

Code:
```cpp
const int buttonPin = 2; 
int timer = 200;           // The higher the number, the slower the timing.
int ledPins[] = { 7, 4, 3, 6, 5, };       // an array of pin numbers to which LEDs are attached
int pinCount = 7;           // the number of pins (i.e. the length of the array)
int buttonState = 0;
int thisPin = 0;

void setup() {
  // the array elements are numbered from 0 to (pinCount - 1).
  // use a for loop to initialize each pin as an output:
  for (int thisPin = 0; thisPin < pinCount; thisPin++) {
    pinMode(ledPins[thisPin], OUTPUT);
  }
  pinMode(buttonPin, INPUT);
}

void loop() {
  //read state of pushbutton value
  buttonState = digitalRead(buttonPin);

  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPins[thisPin], HIGH);
 
  }
 // loop from the lowest pin to the highest: 
  for (int thisPin = 0; thisPin < pinCount; thisPin++) {
    // turn the pin on:
    digitalWrite(ledPins[thisPin], HIGH);
    delay(timer);
    // turn the pin off:
    digitalWrite(ledPins[thisPin], LOW);
//for button being pushed
;
  }

  // loop from the highest pin to the lowest:
  for (int thisPin = pinCount - 1; thisPin >= 0; thisPin--) {
    // turn the pin on:
    digitalWrite(ledPins[thisPin], HIGH);
    delay(timer);
    // turn the pin off:
    digitalWrite(ledPins[thisPin], LOW); 
    
    } }

 

```
