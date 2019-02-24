Hey there, everyone! I'm still trying to get the hang of analogWrite. Specifically, I'm messing with the RGB pin and its controls. I'm trying to have the it alternate/fade through different colors to no avail, being that each of the bulbs would turn on simultaneously rather than at the same time. I turned off the gPin just so I can have a color other than white appear (magenta, as a mix of red and blue).

You can find that code here:
`int brightness = 0;
int fadeAmount = 5;

const int rPin = 9;
const int gPin = 10;
const int bPin = 11;

void setup() {
  // put your setup code here, to run once: tell the microcontroller what pin is an output
    pinMode(rPin, OUTPUT);
    pinMode(gPin, OUTPUT);
    pinMode(bPin, OUTPUT);

}
void loop() {
  analogWrite(rPin, brightness);

  // change the brightness for next time through the loop:
  brightness = brightness + fadeAmount;

  // reverse the direction of the fading at the ends of the fade:
  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }
  // wait for 30 milliseconds to see the dimming effect
  delay(30);

    /*analogWrite(gPin, brightness);

  // change the brightness for next time through the loop:
  brightness = brightness + fadeAmount;

  // reverse the direction of the fading at the ends of the fade:
  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }
  // wait for 30 milliseconds to see the dimming effect
  delay(30);*/

    analogWrite(bPin, brightness);

  // change the brightness for next time through the loop:
  brightness = brightness + fadeAmount;

  // reverse the direction of the fading at the ends of the fade:
  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }
  // wait for 30 milliseconds to see the dimming effect
  delay(30);
}`

As far as the midterm, I’ve decided to theme my creation around city nightlife. Specifically, I’d like to capture the mysterious, eerie atmosphere that only neon lights and store signs can provide. I also want to integrate some “flickering” lights, if possible, in addition to playing with both front, and backlit signs. I’d also want to throw in some posters to add to the clutter of it all. I’d like to make a diorama-like collage that references or encompasses this theme, but without any specificities. I’m going for a more abstract piece rather than a realistic model.

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/52914579_2324339197813511_4262314046922948608_n.jpg?_nc_cat=100&_nc_ht=scontent-lga3-1.xx&oh=543947c2b93dea51467adc9ad3bfdc9a&oe=5CEF2319)