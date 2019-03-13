Hey there! So I got the Servo Motor up and running. The sweep code was a success! I didn't even hook it up to the breadboard, I actually plugged the servo straight into the Arduino to get it going. Sadly, I didn't get to document any pictures or video at this stage.

However, I did try hooking it up to the potentiometer for the Knob code. Check out the setup:

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/53589935_367647887412431_3496523203407249408_n.jpg?_nc_cat=106&_nc_ht=scontent-lga3-1.xx&oh=9c02978a14ea8fb3c55e3ed5dfb56dd8&oe=5D08249A)

Note how I used wires instead of a 3 Pin header!

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/53160508_408140849962720_4591301648374038528_n.jpg?_nc_cat=104&_nc_ht=scontent-lga3-1.xx&oh=1802f1c427f09502640a0ab5747f676b&oe=5D1DF30C)

The code ended up being really glitchy when I uploaded it to the Arduino. I figured it was 'cause the potentiometer I was using was tough to plug into the breadboard, so it was a shaky connection. But after trying to push it into the breadboard a few times, I guess that wasn't the case. The servo is supposed to correspond to the knob movements, but it would still move regardless whether I was touching it or not. Check out [this video](https://youtu.be/1d-LWqYMEa0) to see what I mean.

To mess with the Sweep code a little bit, all I did was change the positioning of the servo. Instead of inching to 180 counting by 1, I made it go straight to 180 and back. So I changed this:

`for (pos = 0; pos <= 180; pos += 1)`

to this:

`for (pos = 0; pos <= 180; pos += 180)`

I also changed the delay from 15 ms to 300 ms for a longer wait in between (it _is_ swiping straight from 0 to 180 real quick you know).

When I got the code into the Arduino it ended up looking like windshield wipers. Or at least, that's what it reminded me of. Check out the video [here](https://youtu.be/5E67a26NQko)! And the code below:

`
#include <Servo.h>

Servo myservo;  // create servo object to control a servo
// twelve servo objects can be created on most boards

int pos = 0;    // variable to store the servo position

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}

void loop() {
  for (pos = 0; pos <= 180; pos += 180) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(300);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 180; pos >= 0; pos -= 180) { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(300);                       // waits 15ms for the servo to reach the position
  }
}`

On that note, Alexa, play Take Me Home, Country Roads.