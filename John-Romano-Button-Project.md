For this week I decided to make a project where pushing the button makes the LED light blink. I wanted the speed of the push to affect the speed of the blink. 

Here is the [video](https://www.youtube.com/watch?v=eh3uyRNjzkM) to my project. 

I basically took what we learned last week and expanded on it.

```cpp
int inPin = 2;                  // the number of the input pin
int outPin = 13;                // the number of the output pin

int ledValue = LOW;             // previous value of the LED
long ledStartTime = 0;          // will store last time LED was updated
long ledBlinkInterval = 1000;   // interval at which to blink (milliseconds)


int reading = HIGH;
long pressTime = 0;       // will store the time that the button was pressed


void setup()
{
  pinMode(inPin, INPUT);
  pinMode(outPin, OUTPUT);
}

void loop()
{

  reading = digitalRead(inPin);

  if (reading == LOW && pressTime == 0) {
    pressTime = millis();
  }

  if (reading == HIGH && pressTime != 0) {
    ledBlinkInterval = millis() - pressTime;
    pressTime = 0;
  }
  if (millis() - ledStartTime > ledBlinkInterval) {
    ledStartTime = millis();

    if (ledValue == LOW)
      ledValue = HIGH;
    else
      ledValue = LOW;

    digitalWrite(outPin, ledValue);
  }
}
```

> John- this is great, very elegant interaction. I really like this even though it doesn't strictly follow the assignment in that I wanted you to try to use arrays. very elegant code and great use of `millis()`!