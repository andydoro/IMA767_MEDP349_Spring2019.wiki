I really like the way that the rainbow light sculpture looks and works so I am going to make something similar to it. I was thinking of making it with the glue sticks as well but I don't think I will make it an archway. I am not sure what I want to do with it yet but I was thinking of maybe making a rainbow design out of the glue sticks. Almost like a neon rainbow sign.

![](https://i.postimg.cc/3whtxMv1/image.jpg)

Here is a [link](https://youtu.be/HdR5zWxMit8) to my video for making the RGB LED change colors 

```cpp
int redPin = 9;
int greenPin = 10;
int bluePin = 11;
 
void setup()
{
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);  
}
 
void loop()
{
  setColor(255, 0, 0);  // red
  delay(1000);
  setColor(0, 255, 0);  // green
  delay(1000);
  setColor(0, 0, 255);  // blue
  delay(1000);
  setColor(255, 255, 0);  // yellow
  delay(1000);  
  setColor(80, 0, 80);  // purple
  delay(1000);
  setColor(0, 255, 255);  // aqua
  delay(1000);
}
 
void setColor(int red, int green, int blue)
{
  #ifdef COMMON_ANODE
    red = 255 - red;
    green = 255 - green;
    blue = 255 - blue;
  #endif
  analogWrite(redPin, red);
  analogWrite(greenPin, green);
  analogWrite(bluePin, blue);  
}
```

> this is a good start and good practice for using color LEDs in your midterm project. I think you should experiment with different code techniques to do more gradual color shifts.