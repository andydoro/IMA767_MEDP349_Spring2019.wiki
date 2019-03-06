```cpp
/**
 * Copyright (c) 2015 by http://www.electrominds.com
 * Simple Arduio Theremin "Theremino" Project
 * Project URL: http://www.electrominds.com/projects/simple-arduino-theremin-theremino
 *
 * This file is free software; you can redistribute it and/or modify
 * it under the terms of either the GNU General Public License version 2
 * or the GNU Lesser General Public License version 2.1, both as
 * published by the Free Software Foundation.
 *
 * Required libraries:
 * NewPing: https://bitbucket.org/teckel12/arduino-new-ping/downloads/NewPing_v1.9.1.zip
 * toneAC: https://bitbucket.org/teckel12/arduino-toneac/downloads/toneAC_v1.2.zip
 */
 
#include <NewPing.h>
#include <toneAC.h>

#define DEBUG         false // Set to true to enable Serial debug
#define TONE_PIN      8
#define TONE_VOLUME   10   // 1-20
#define TRIGGER_PIN   12   // Board pin tied to trigger pin on the ultrasonic sensor.
#define ECHO_PIN      11   // Board pin tied to echo pin on the ultrasonic sensor.
#define MAX_DISTANCE  200  // Maximum distance we want to ping for (in centimeters). Maximum sensor distance is rated at 400-500cm.

NewPing sonar(TRIGGER_PIN, ECHO_PIN, MAX_DISTANCE); 

void setup() {
  if (DEBUG) {
    Serial.begin(115200);
    Serial.println("Theremino starting");
  }
}

void loop() {
  delay(30); // Wait 30ms between pings (about 33 pings/sec). 29ms should be the shortest delay between pings.
  unsigned long uS = sonar.ping(); // Send ping, get ping time in microseconds (uS).
  
  if (DEBUG) Serial.println(uS);
    
  if (uS > 2000) { // Range is about 0-30 cm from sensor
    toneAC(0); // Turn sound off when not in range
    if (DEBUG) Serial.println("No tone");
  } else {
    int freq = 2000 - uS / 1.5; // Get sound frequency
    toneAC(freq, TONE_VOLUME); // Play it!
    if (DEBUG) Serial.println(freq);
  }
}
```

"Theremin":<br>
[Link to Vimeo](https://vimeo.com/321633054)

Midterm:<br>
For the midterm, I've slowly started moving from conceptualizing to gathering materials. I picked up a cheap mason jar to experiment with from Michaels. I decided to shift from stars to leaves, with the idea of projecting a sort of gothic imagery with the LED lights.

I need to buy paint (though I may have what I need already) and start assembling the physical components. I also need to continue research on a controller I can install in the mason jar to control the LED and work on the code. 

I've been considering something like a Lilypad. This would be the right shape to place in the jar and should provide the right voltage to an LED. I need to delve deeper into the "computing" part of physical computing now and move into prototyping.

![](https://i.imgur.com/MzyxhkS.jpg)
![](https://i.imgur.com/BBM3StV.jpg)



