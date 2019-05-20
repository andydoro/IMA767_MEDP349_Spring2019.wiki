Hey there, everyone! Long time no post, I know. But today I bring to you...my final project.
Never thought this day would come but here it is.

So the idea is having a stage that you can mechanically puppeteer. Originally I had lights, sound, and motion in mind; but a lot of the elements put together was outside of my time and knowledge constraints. I wasn't the most comfortable with mixing of mediums like that yet. I had to scrap sound entirely and stick with just lights and motion.

After working with foam board for my midterm project, I decided to use it again for this project. I found it to be the most versatile in terms of both holding its shape and housing the circuitry. Since this is more of a three-dimensional piece I ditched using a shadowbox like I did for the last one (and they're also ridiculously expensive?? for who knows what reason). And to hold it all together I just used hot glue. After carrying this thing to and from campus a good handful of times, I'd say it held together pretty well.

I also intended on painting the set, so I used watercolor paper (it's also pretty sturdy in comparison to print paper or cardstock). But time constraints got the better of me again. So just to get a sense of what I wanted it to look like, I doodled it out with pen. It still makes for a great platform for doodles if that's what it ended up being. Viking ship at sea seemed to be the most fitting for a thunderstorm type of effect.

Sadly I didn't take any photos during this stage-building process so here's a drawing:

[ PICTURE ]

The circuitry took the longest, mostly because this was my first time working with this kind of sensor. I soldered the pins and tried working with a tutorial I found on Adafruit [here](https://learn.adafruit.com/adafruit-apds9960-breakout). When you put the code in, it should spit out the gestures it senses on the Serial Monitor. But when I first tried using it, the device didn't initialize correctly. Professor Doro came to the rescue in the lab and got it working right (even though I honestly don't know what he did differently than what I was already doing, sad reacts only). I was using the Arduino Uno for everything, so I used pins A4 and A5 as a replacement for SCL and SDA.

[ PICTURES ]

As a test, I decided to use the input from the sensor for the knightrider code we did earlier in class, just as a test. But after already having the code in there, I decided to use it to my advantage and play with it to get some other light effects. I changed the pin numbers and the delay intervals to get a "lightning" effect, which built the foundation for the rest of the project. And what I originally envisioned is for lights to be turned on when your hand is waved over it (much like Cynthia's panels for her final project!) so I added an additional knightrider effect that turned on each of the lights one by one. Hooking up the wiring, even for the breadboard was a doozy if you want to manipulate 10 separate LEDs. You can say I got a little frustrated lol

[ PICTURE ]

In addition, I also decided to get the servo motor hooked up as well. Instead of swiping back and forth like our homework, I was trying to figure out a way to have the "gestures" picked up by the sensor to dictate the positioning of the motor (like how the code reads it from 0 to 180). I used [this](https://www.arduino.cc/en/Reference/ServoWrite) as a reference to get the servo to move and stop in one place.

[VIDEO]

GREAT so now that everything's working on the breadboard, it's time to move it on over to the perfboard for a more permanent fixture. This was my first time making a circuit this permanent so bare with me, I tried to make it as tidy as possible. I wanted all the wires both to connect to the Arduino without straining, and keeping the wires both as organized and flat as possible for discreteness. So I lined up my LEDs in a row, and I soldered all the grounds together to share a row much like a breadboard, just so I don't have to connect ground to various different places. I also routed ground and 5V to the same place on the perfboard to keep it neat. And miraculously, it still worked! Check it out below:

[PICTURES & PART ONE]

^ This video is using the knightrider code.I uploaded the original knightrider code to the board and it lit up much brighter (which is what I intended for, they are lighting up a whole "stage" after all), even in its early stages on the breadboard and different LEDs. So the weird thing is, even with both the servo and the sensor hooked up to the LEDs, they still glowed dimmer with the final code.  I'll leave my code below for you all to look at later on.

B'anyway, time to hook it up to the actual stage.

