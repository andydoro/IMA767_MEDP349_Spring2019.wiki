For the array, I basically combined the array code with the push-button one, so every time the button is pressed, the lights would turn on. I also reordered the ledPins so its more Knightrider like. Check out the video [here](https://youtu.be/HjBfzSHgFR8)!

Here are a few pictures of my breadboard layout. Being that it used multiple LEDs, it's practically the same setup as my Knightrider assignment, with the addition of a pushbutton.

![](https://scontent-lga3-1.xx.fbcdn.net/v/l/t1.15752-9/53003642_632698863817710_2292087568994402304_n.jpg?_nc_cat=100&_nc_ht=scontent-lga3-1.xx&oh=82ccec4cb6c4809933e2c82aa226588a&oe=5CE5147A)

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/52717051_2699794090061475_338922891598888960_n.jpg?_nc_cat=107&_nc_ht=scontent-lga3-1.xx&oh=bc12daea228c9c7c57dff276427f9b68&oe=5D182149)

> mesmerizing effect! please make sure to include your code, however :) would love to see how you made this work.

Edit: How could I forget to put the code in here?! LOL Sorry about that folks. You can find the code I used below:

``const int buttonPin = 8;     // the number of the pushbutton pin
int timer = 30;           // The higher the number, the slower the timing.
int ledPins[] = {
  2, 3, 4, 5, 6
};       // an array of pin numbers to which LEDs are attached
int pinCount = 5;           // the number of pins (i.e. the length of the array)
int buttonState = 0;         // variable for reading the pushbutton status

void setup() {
  // the array elements are numbered from 0 to (pinCount - 1).
  // use a for loop to initialize each pin as an output:
  for (int thisPin = 0; thisPin < pinCount; thisPin++) {
    pinMode(ledPins[thisPin], OUTPUT);
  }
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the button is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
  // loop from the lowest pin to the highest:
  for (int thisPin = 0; thisPin < pinCount; thisPin++) {
    // turn the pin on:
    digitalWrite(ledPins[thisPin], HIGH);
    delay(timer);
    // turn the pin off:
    digitalWrite(ledPins[thisPin], LOW);

  }

  // loop from the highest pin to the lowest:
  for (int thisPin = pinCount - 1; thisPin >= 0; thisPin--) {
    // turn the pin on:
    digitalWrite(ledPins[thisPin], HIGH);
    delay(timer);
    // turn the pin off:
    digitalWrite(ledPins[thisPin], LOW);
  }
  }
}``