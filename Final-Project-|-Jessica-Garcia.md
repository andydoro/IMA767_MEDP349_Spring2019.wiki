Hey there, everyone! Long time no post, I know. But today I bring to you...my final project.
Never thought this day would come but here it is.

So the idea is having a stage that you can mechanically puppeteer. Originally I had lights, sound, and motion in mind; but a lot of the elements put together was outside of my time and knowledge constraints. I wasn't the most comfortable with mixing of mediums like that yet. I had to scrap sound entirely and stick with just lights and motion.

After working with foam board for my midterm project, I decided to use it again for this project. I found it to be the most versatile in terms of both holding its shape and housing the circuitry. Since this is more of a three-dimensional piece I ditched using a shadowbox like I did for the last one (and they're also ridiculously expensive?? for who knows what reason). And to hold it all together I just used hot glue. After carrying this thing to and from campus a good handful of times, I'd say it held together pretty well.

I also intended on painting the set, so I used watercolor paper (it's also pretty sturdy in comparison to print paper or cardstock). But time constraints got the better of me again. So just to get a sense of what I wanted it to look like, I doodled it out with pen. It still makes for a great platform for doodles if that's what it ended up being. Viking ship at sea seemed to be the most fitting for a thunderstorm type of effect.

Sadly I didn't take any photos during this stage-building process so here's a drawing:

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/61228943_2282780168704058_1763901540428414976_n.jpg?_nc_cat=106&_nc_ht=scontent-lga3-1.xx&oh=1537b4afa04cf3655c4865cd38ed967e&oe=5D9B4924)

The circuitry took the longest, mostly because this was my first time working with this kind of sensor. I soldered the pins and tried working with a tutorial I found on Adafruit [here](https://learn.adafruit.com/adafruit-apds9960-breakout). When you put the code in, it should spit out the gestures it senses on the Serial Monitor. But when I first tried using it, the device didn't initialize correctly. Professor Doro came to the rescue in the lab and got it working right (even though I honestly don't know what he did differently than what I was already doing, sad reacts only). I was using the Arduino Uno for everything, so I used pins A4 and A5 as a replacement for SCL and SDA.

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60921359_406684943507089_7491302096784850944_n.jpg?_nc_cat=102&_nc_ht=scontent-lga3-1.xx&oh=eb4f06de5583d97fe88ebcac4520d480&oe=5D9FAC89)

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60791320_2363478387259902_4372687641208946688_n.jpg?_nc_cat=107&_nc_ht=scontent-lga3-1.xx&oh=05eebce5899dc7258b0b35b054df0e09&oe=5D51259F)


As a test, I decided to use the input from the sensor for the knightrider code we did earlier in class, just as a test. But after already having the code in there, I decided to use it to my advantage and play with it to get some other light effects. I changed the pin numbers and the delay intervals to get a "lightning" effect, which built the foundation for the rest of the project. And what I originally envisioned is for lights to be turned on when your hand is waved over it (much like Cynthia's panels for her final project!) so I added an additional knightrider effect that turned on each of the lights one by one. Hooking up the wiring, even for the breadboard was a doozy if you want to manipulate 10 separate LEDs.

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60516269_1214374592072401_2213128512267616256_n.jpg?_nc_cat=110&_nc_ht=scontent-lga3-1.xx&oh=64c32235fe2c9993a3b1c49b48e98035&oe=5D5ABB81)

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60616768_2416720315227639_202104857253904384_n.jpg?_nc_cat=103&_nc_ht=scontent-lga3-1.xx&oh=e42687b89de86b503b77cb1d0ff52579&oe=5D6493D3)

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/61000687_2331463786917371_8847084695012245504_n.jpg?_nc_cat=106&_nc_ht=scontent-lga3-1.xx&oh=282c20afb4dd1f282e5176a8f627327c&oe=5D67CFE6)

In addition, I also decided to get the servo motor hooked up as well. Instead of swiping back and forth like our homework, I was trying to figure out a way to have the "gestures" picked up by the sensor to dictate the positioning of the motor (like how the code reads it from 0 to 180). I used [this](https://www.arduino.cc/en/Reference/ServoWrite) as a reference to get the servo to move and stop in one place. Initially I was thinking of using it as a trapdoor on stage, but it wouldn't be as visible on stage if you were to look at it from the front. So the rotation of the servo would move props for the set in the back. I ended up scrapping it in the end mostly because it fell apart in transit and I returned the hot glue gun to a friend already so...oh well. You can say I got a little frustrated trying to string all the circuitry together. Please excuse the gesture, it took me all day to get it working.

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60647977_695245407584125_2310485349169627136_n.jpg?_nc_cat=110&_nc_ht=scontent-lga3-1.xx&oh=7119eaeeaed73f81d1cc02ba2ca78b73&oe=5D586B30)

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60674017_2162168067211757_2968349668901126144_n.jpg?_nc_cat=104&_nc_ht=scontent-lga3-1.xx&oh=69644deab7efb27ff11733f2d0dd4d47&oe=5D99D953)

GREAT so now that everything's working on the breadboard, it's time to move it on over to the perfboard for a more permanent fixture. This was my first time making a circuit this permanent so bare with me, I tried to make it as tidy as possible. I wanted all the wires both to connect to the Arduino without straining, and keeping the wires both as organized and flat as possible for discreteness. So I lined up my LEDs in a row, and I soldered all the grounds together to share a row much like a breadboard, just so I don't have to connect ground to various different places. I also routed ground and 5V to the same place on the perfboard to keep it neat. And miraculously, it still worked! Check it out below, and the video [here](https://l.facebook.com/l.php?u=https%3A%2F%2Fyoutu.be%2Fj4XOel67ADE%3Ffbclid%3DIwAR1PH3NcihsIH041y1UKKdnqjvsJ0lBC06zOTTCJgBxf67K5EZ5ibkFpjes&h=AT2VrrSIPft7_NhmjC3L14Fu29lusmpCzGd4WJzFReWMbTe95iwe2QR-9OujBp9dr3dLoEE6TR5OGg_V5VFEl9qsOh7mki2lHnGkRXCqRhM23P2FvpUnZsFYTYDpkV5W1sJR1A):

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60499489_759629991231485_6219328844671746048_n.jpg?_nc_cat=103&_nc_ht=scontent-lga3-1.xx&oh=d34adaeda23f9adfbeb9bc38b290b3b4&oe=5D50D3DC)

^ This video is using the knightrider code.I uploaded the original knightrider code to the board and it lit up much brighter (which is what I intended for, they are lighting up a whole "stage" after all), even in its early stages on the breadboard and different LEDs. So the weird thing is, even with both the servo and the sensor hooked up to the LEDs, they still glowed dimmer with the final code.  I'll leave my code below for you all to look at later on. Check out the [video](https://youtu.be/l8liB0gjufU)!

B'anyway, time to hook it up to the actual stage. I had a foamboard panel resting on the top, and instead of cutting individual openings for the LEDs to poke out of, I just decided to cut a whole rectangle out just for them. I never ended up making the housing unit for the circuitry. And now that I'm looking at it, it probably would've been a smarter idea to hide the circuitry underneath the panel within the top part of the stage; but that would require the Arduino to be squeezed through to the other side, or a resoldering of wires so they fit through the hole in the panel. But I guess I'll keep that in mind for a later time.

I also ran into difficulty with making the servo motor discrete, because I didn't want the wires to show on stage in front of the backdrop (which I had already glued to the foamboard) so it's just another reason why I didn't include it in its final stages.

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60631153_2076317609339220_4101510668929204224_n.jpg?_nc_cat=100&_nc_ht=scontent-lga3-1.xx&oh=4a83ee03de7370e59db616eacc310c46&oe=5D66E850)

The dimness of the LEDs doesn't really play into the theme that well. Especially considering how big the stage is and how much space it has to illuminate. If there's a way to get it brighter, let me know! I'd love to see this lil stage at its peak. I tried turning the lights off and testing it again at home, and this is what the stage looks like with all the LEDs lit with the gesture code:

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60501259_2392033737507567_5672297796691034112_n.jpg?_nc_cat=102&_nc_ht=scontent-lga3-1.xx&oh=670a6af04c92de4379531dd94f671e42&oe=5D6E1D22)

It's funny 'cause even the LED on the 9V adapter I had it hooked up to was brighter than they were. So bright that I was able to have a whole shadow puppet show with them. Possible inspo for another project? Perhaps.

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60429448_2247204965368823_7215053987899244544_n.jpg?_nc_cat=100&_nc_ht=scontent-lga3-1.xx&oh=ab0233c6ce77eba3b57c9cafc8801350&oe=5D9B2A99)

![](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-9/60940728_677004482749243_3682275896099602432_n.jpg?_nc_cat=104&_nc_ht=scontent-lga3-1.xx&oh=5e883deceed392ad191c879f49154e6b&oe=5D60194A)

A little underwhelming of a display, I have to admit. But I'm glad the sensor and the LEDs/motor ended up working! That's more than I initially thought I was capable of accomplishing. I was hesitant going into this final project, mostly because I didn't feel comfortable working with these new materials, but that's the whole point of the class. Sometimes I forget how straightforward the content can be sometimes. Physical computing was something totally outside of my skillset, but I'm happy to say that I'm more comfortable working with it now. FINAL RESULT VIDEOS [HERE]( https://youtu.be/SrIFzIXARPU) AND [HERE](https://youtu.be/y-OdvcPS4_E)!

It's been fun y'all! I'll leave my code below. I'm looking forward to having classes with ya in the future. And @Doro, thanks for making Wednesday nights both informative and literally & figuratively lit.

CODE:


```cpp
#include "Adafruit_APDS9960.h"
Adafruit_APDS9960 apds;

#include <Servo.h> 
Servo myservo;

const int buttonPin = 8;     // the number of the pushbutton pin
int timer = 30;           // The higher the number, the slower the timing.
int ledPins[] = {
  2, 3, 4, 5, 6
};       // an array of pin numbers to which LEDs are attached
int pinCount = 5;           // the number of pins (i.e. the length of the array)
// the setup function runs once when you press reset or power the board



void thunder(void) {
    //int delay(500); the time (in milliseconds) to pause between LEDs
                       //make smaller for quicker switching and larger for slower
  digitalWrite(7, HIGH);  //Turns on LED 1  (port 2)
  delay(10);                //waits delayTime milliseconds
  digitalWrite(12, HIGH);  //Turns on LED 2  (port 3)
  delay(30);                //waits delayTime milliseconds
  digitalWrite(2, HIGH);  //Turns on LED 3 (port 4)
  delay(20);                //waits delayTime milliseconds
  digitalWrite(5, HIGH);  //Turns on LED 4 (port 5)
  delay(40);                //waits delayTime milliseconds
  digitalWrite(8, HIGH); //Turns on LED 5 (port 6)
  delay(10);
  digitalWrite(4, HIGH);  //Turns on LED 1  (port 2)
  delay(10);                //waits delayTime milliseconds
  digitalWrite(10, HIGH);  //Turns on LED 2  (port 3)
  delay(30);                //waits delayTime milliseconds
  digitalWrite(6, HIGH);  //Turns on LED 3 (port 4)
  delay(20);                //waits delayTime milliseconds
  digitalWrite(3, HIGH);  //Turns on LED 4 (port 5)
  delay(40);                //waits delayTime milliseconds
  digitalWrite(11, HIGH); //Turns on LED 5 (port 6)
  delay(10);

  digitalWrite(7, LOW);  //Turns on LED 5 (port 6)
  delay(20);                //waits delayTime milliseconds
  digitalWrite(12, LOW);  //Turns on LED 4 (port 5)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(2, LOW);  //Turns on LED 3 (port 4)
  delay(10);                //waits delayTime milliseconds
  digitalWrite(5, LOW);  //Turns on LED 2 (port 3)
  delay(30);               //waits delayTime milliseconds
  digitalWrite(8, LOW);  //Turns on LED 1 (port 2)
  delay(10);
  digitalWrite(4, LOW);  //Turns on LED 1  (port 2)
  delay(10);                //waits delayTime milliseconds
  digitalWrite(10, LOW);  //Turns on LED 2  (port 3)
  delay(30);                //waits delayTime milliseconds
  digitalWrite(6, LOW);  //Turns on LED 3 (port 4)
  delay(20);                //waits delayTime milliseconds
  digitalWrite(3, LOW);  //Turns on LED 4 (port 5)
  delay(40);                //waits delayTime milliseconds
  digitalWrite(11, LOW); //Turns on LED 5 (port 6)
  delay(10);
}

void light(void) {
  digitalWrite(2, HIGH);  //Turns on LED 1  (port 2)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(3, HIGH);  //Turns on LED 2  (port 3)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(4, HIGH);  //Turns on LED 3 (port 4)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(5, HIGH);  //Turns on LED 4 (port 5)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(6, HIGH); //Turns on LED 5 (port 6)
  delay (50);
  digitalWrite(7, HIGH);  //Turns on LED 1  (port 2)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(8, HIGH);  //Turns on LED 2  (port 3)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(10, HIGH);  //Turns on LED 3 (port 4)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(11, HIGH);  //Turns on LED 4 (port 5)
  delay(50);                //waits delayTime milliseconds
  digitalWrite(12, HIGH); //Turns on LED 5 (port 6)
  delay (50);

}

void setup() {
  Serial.begin(115200);

  if (!apds.begin()) {
    Serial.println("failed to initialize device! Please check your wiring.");
  }
  else Serial.println("Device initialized!");

  //gesture mode will be entered once proximity mode senses something close
  apds.enableProximity(true);
  apds.enableGesture(true);

myservo.attach(9);

}

// the loop function runs over and over again forever
void loop() {
  //read a gesture from the device
  uint8_t gesture = apds.readGesture();
 if (gesture == APDS9960_DOWN) {
    myservo.write(180); Serial.println("v");
  };
  if (gesture == APDS9960_UP) {
    myservo.write(0); Serial.println("^");
  };
  if (gesture == APDS9960_LEFT) {
    thunder(); Serial.println("<");
  };
  if (gesture == APDS9960_RIGHT) {
    light(); Serial.println(">");
  };
}
```