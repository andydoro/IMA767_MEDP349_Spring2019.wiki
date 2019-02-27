This week, I opted to expand on my project from last week, modifying the code to make use of arrays and for loops.  More details in the video below.

```cpp
/*Modified from:
  Exploring Arduino - Code Listing 5-2: Pentatonic Micro Piano
  http://www.exploringarduino.com/content/ch5

  Copyright 2013 Jeremy Blum ( http://www.jeremyblum.com )

  used for basis of code

  and

  https://create.arduino.cc/projecthub/executeli/unravel-preset-piano-easy-arduino-even-a-ghoul-can-make-it-17c472?ref=tag&ref_id=piano&offset=2
  by ExeCuteLi

  used for basis of wiring and some code elements
*/

//Pentatonic Piano
//C D E G A

#include "pitches.h"
#define ACTIVATED LOW

const int SPEAKER = 11;
const int LED = 13;

int Buttons[5] = {2, 3, 4, 6, 8}; //array to store Pins
int Notes[5] = {131, 147, 165, 196, 220}; //array to store notes

void setup()
{
  int i;
  Serial.begin(9600);
  pinMode(LED, OUTPUT);
  for (i = 0; i < sizeof(Buttons); i++) {
    pinMode (Buttons[i], INPUT);
    digitalWrite(Buttons[i], HIGH);
  }
  digitalWrite(LED, LOW);
}

void loop()
{
  int i;
  for (i = 0; i < sizeof(Notes); i++) {
    while (digitalRead(Buttons[i]) == ACTIVATED)
      tone(SPEAKER, Notes[i]);
  }
  noTone(SPEAKER);
}
```

![Breadboard Layout](https://i.imgur.com/iOhGTIM.png)

"Pentatonic Piano Revisited":
[Link to Vimeo](https://vimeo.com/320064268)