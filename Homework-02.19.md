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

const int BUTTON_C = 2; //Button Pin 2 triggers C3 Note
const int BUTTON_D = 3; //Button Pin 3 triggers D3 Note
const int BUTTON_E = 4; //Button Pin 4 triggers E3 Note
const int BUTTON_G = 6; //Button Pin 6 triggers G3 Note
const int BUTTON_A = 8; //Button Pin 8 triggers A3 Note

void setup()
{
  Serial.begin(9600);
  pinMode(LED, OUTPUT);
  pinMode (BUTTON_C, INPUT);
  digitalWrite(BUTTON_C, HIGH);
  pinMode(BUTTON_D, INPUT);
  digitalWrite(BUTTON_D, HIGH);
  pinMode(BUTTON_E, INPUT);
  digitalWrite(BUTTON_E, HIGH);
  pinMode(BUTTON_G, INPUT);
  digitalWrite(BUTTON_G, HIGH);
  pinMode(BUTTON_A, INPUT);
  digitalWrite(BUTTON_A, HIGH);
  digitalWrite(LED, LOW);
}

void loop()
{
  while (digitalRead(BUTTON_C) == ACTIVATED)
    tone(SPEAKER, NOTE_C3);
  while (digitalRead(BUTTON_D) == ACTIVATED)
    tone(SPEAKER, NOTE_D3);
  while (digitalRead(BUTTON_E) == ACTIVATED)
    tone(SPEAKER, NOTE_E3);
  while (digitalRead(BUTTON_G) == ACTIVATED)
    tone(SPEAKER, NOTE_G3);
  while (digitalRead(BUTTON_A) == ACTIVATED)
    tone(SPEAKER, NOTE_A3);
  noTone(SPEAKER);
}
```

![Breadboard Layout](https://imgur.com/a/QKM8spX)
<blockquote class="imgur-embed-pub" lang="en" data-id="a/QKM8spX"><a href="//imgur.com/QKM8spX"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

"Pentatonic Piano":
[Link to Vimeo](placeholder)