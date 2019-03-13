```cpp
//Code and tutorial by Darwin Dela Cruz
//https://www.hackster.io/darwindelacruz/how-to-control-single-servo-motor-by-joystick-c57395


#include <Servo.h>
#define SERVO_PIN 9
#define GROUND_JOY_PIN A3            //joystick ground pin will connect to Arduino analog pin A3
#define VOUT_JOY_PIN A2              //joystick +5 V pin will connect to Arduino analog pin A2
#define XJOY_PIN A1                  //X axis reading from joystick will go into analog pin A1
Servo myservo ;

void setup()
{
  Serial.begin(9600);
  pinMode(VOUT_JOY_PIN, OUTPUT) ;    //pin A3 shall be used as output
  pinMode(GROUND_JOY_PIN, OUTPUT) ;  //pin A2 shall be used as output
  digitalWrite(VOUT_JOY_PIN, HIGH) ; //set pin A3 to high (+5V)
  digitalWrite(GROUND_JOY_PIN, LOW) ; //set pin A3 to low (ground)
  myservo.attach(9);
}

void loop()
{
  delay(200);
  int joystickXVal = analogRead(XJOY_PIN) ;  //read joystick input on pin A1
  Serial.print(joystickXVal);                //print the value from A1
  Serial.println(" = input from joystick");  //print "=input from joystick" next to the value
  Serial.print((joystickXVal + 520) / 10);   //print a from A1 calculated, scaled value
  Serial.println(" = output to servo");      //print "=output to servo" next to the value
  Serial.println() ;
  myservo.write((joystickXVal + 520) / 10);  //write the calculated value to the servo
}
```

"Joystick controlled Servo": [Link to Vimeo](https://vimeo.com/323342873)

Midterm:<br>
_**(Updated Wednesday, March 13, see bottom section)**_
<br>
<br>
Admittedly, I don't have any new documentation for the midterm to show at the moment. However, I feel that I have a good sense of where I stand. I need to paint, purchase the microcontroller and its power source and get the code to run the lighting.

I want to get the Adafruit Circut Playground from the MicroCenter within walking distance from my house, which I've double checked is in stock. I think the onboard LEDs will be helpful in what I'm setting out to do. I've also confirmed I have paint, so I know my situation with materials. My delay is honestly related time and money, but I suspect I should be able to take care of both by Friday, leaving me the rest of the weekend and led up Tuesday to build. 

![](https://i.imgur.com/KcqT8uf.png)
![](https://i.imgur.com/8Yu9b8X.png)

I don't think the scope of my project is too lofty or difficult to complete by that point. I would have by this point had a better handle on the code, but I still have time to find that.

_**Update: Wednesday, March 13**_

I've begun experimenting with the Circut Playground's functionality by using MakeCode to get a feel for the device virtually. I'm experimenting with having a series of green and white lights, using a sparkle animation to create some movement in the lights versus being static (almost like a candle flickering). This way I can have a sense of what I'm setting out to do when I have the Circut Playground in hand. 

https://makecode.com/_E2TJzp6eT7W3

