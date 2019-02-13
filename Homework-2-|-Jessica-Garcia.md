Good evening, everyone! I just started working with Arduino today, and I guess you can say I've learned a lot myself through this whole tinkering process.

I finally got my hands on the breadboard and got the LED to blink and everything! Check out the video [here](https://www.youtube.com/watch?v=2ql84nj9oNk&feature=youtu.be&fbclid=IwAR3x2b5J4DHMzzI9zT4r7mbugAHO_KNL9evEYzPT0aBNtE5gIGHC8ZIjRUM)!

Notice how there's no resistors only because the LEDs don't light up strong enough when I use them. I had to shift the power from 5V to 3.3V

![](https://scontent-iad3-1.xx.fbcdn.net/v/t1.15752-9/51756937_268952774033507_4347426541949419520_n.jpg?_nc_cat=100&_nc_ht=scontent-iad3-1.xx&oh=b3a12a7087871c3ce9278bf4d1aa0b8c&oe=5CE282CA)

Moving onto bigger and better things, I took a crack at the Knightrider. (or at least, following CIRC02) And slowly but surely, I got pretty close! Check out that video [here](https://www.youtube.com/watch?v=4n74uhO7iFk&feature=youtu.be&fbclid=IwAR022ASF3Zy9O2m7wsb5Np5lv4DNhCff-XNk2HjN2kwM5PkQBQQ7YUqjrWw)!

So instead of hooking it up to resistors, I just plugged the ground for each of the LEDs into the blue, ground column of the breadboard, and completed the circuit by hooking up power to the ports.

![](https://scontent-iad3-1.xx.fbcdn.net/v/t1.15752-9/51760955_641994929560661_1485085273028034560_n.jpg?_nc_cat=108&_nc_ht=scontent-iad3-1.xx&oh=858a4401750011e1ead5a6a63930385b&oe=5CE85504)

![](https://scontent-iad3-1.xx.fbcdn.net/v/t1.15752-9/52146351_265069217725998_2031359320137924608_n.jpg?_nc_cat=109&_nc_ht=scontent-iad3-1.xx&oh=950dcbaa59b9ecf80bfdd06544e176ec&oe=5CDD9482)

You can find my code below. Frankly, a lot of it was copypaste, but I'm still tinkering with the code to get it to go back and forth. Let me know what you think!

```cpp
void setup() {
  // put your setup code here, to run once: tell the microcontroller what pin is an output
    pinMode(2,OUTPUT);
    pinMode(3, OUTPUT);
    pinMode(4, OUTPUT);
    pinMode(5, OUTPUT);
    pinMode(6, OUTPUT);
}

void loop(){
  //int delay(500); the time (in milliseconds) to pause between LEDs
                       //make smaller for quicker switching and larger for slower
  digitalWrite(2, HIGH);  //Turns on LED 1  (port 2)
  delay(200);                //waits delayTime milliseconds
  digitalWrite(3, HIGH);  //Turns on LED 2  (port 3)
  delay(200);                //waits delayTime milliseconds
  digitalWrite(4, HIGH);  //Turns on LED 3 (port 4)
  delay(200);                //waits delayTime milliseconds
  digitalWrite(5, HIGH);  //Turns on LED 4 (port 5)
  delay(200);                //waits delayTime milliseconds
  digitalWrite(6, HIGH); //Turns on LED 5 (port 6)
  delay (200);
 
//Turns Each LED Off
  digitalWrite(6, LOW);  //Turns on LED 5 (port 6)
  delay(200);                //waits delayTime milliseconds
  digitalWrite(5, LOW);  //Turns on LED 4 (port 5)
  delay(200);                //waits delayTime milliseconds
  digitalWrite(4, LOW);  //Turns on LED 3 (port 4)
  delay(200);                //waits delayTime milliseconds
  digitalWrite(3, LOW);  //Turns on LED 2 (port 3)
  delay(200);               //waits delayTime milliseconds
  digitalWrite(2, LOW);  //Turns on LED 1 (port 2)
  delay(200);

}
```

See y'all tomorrow!