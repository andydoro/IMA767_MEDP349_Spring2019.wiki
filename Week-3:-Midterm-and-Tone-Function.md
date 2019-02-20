**Midterm Proposal**

For my midterm project, I will create a lamp shade to demonstrate how light is diffused and softened with a light-scattering medium. I will use card stock and tissue paper to the filter light. The paper will be gray, beige, and white; the sheets will be folded, cut, and layered over each other. I will use a LED or incandescent lightbulb. The light source can be either because the project will focus not on the light source but on how the card stock and tissue paper impact the light's harshness. I have brainstormed three variations for the lampshade: a seashell, a cutaway, and a flame. I will work with the paper to identify what variation works best to execute my idea. While each variation demonstrates how light can be diffused, I want to give myself the creative space to make this determination once in the process. 

Ideation sketches:

![](https://i.postimg.cc/LXX9FQ3s/IMG-6606.jpg)

1. Cutaway

![](https://i.postimg.cc/zXSGWhv8/IMG-6610.jpg)

2. Flame

![](https://i.postimg.cc/c13Hx2NK/IMG-6609.jpg)

3. Seashell

![](https://i.postimg.cc/0QMNJHMB/IMG-6607.jpg)

4. Lightbulb

![](https://i.postimg.cc/Bvw6bG6F/IMG-6608.jpg)

**Tone Function**

Video [here.](https://www.youtube.com/watch?v=tFjVqrHXvzg)


```cpp
int buzzer = 12;
int frequency = 330;

void setup() {
  // put your setup code here, to run once:
pinMode(buzzer, OUTPUT);

Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:

if (buzzer > frequency){
    analogWrite (buzzer, frequency);
    delay (1000);
} 
else { analogWrite (buzzer, LOW);
}

tone(buzzer,440); //A
delay(1000);
;

tone(buzzer,370); //F#
delay(1000);

tone(buzzer,330); //E
delay(500);

tone(buzzer,370); //F#
delay(200);

tone(buzzer,330); //E
delay(400);

tone(buzzer,294); //D
delay(500);

tone(buzzer,330); //E
delay(500);

}


```

> your code looks good, but really for `analogWrite` you should enter a value between 0 and 255 (perhaps 0 in this case?). `digitalWrite` is for writing values of `HIGH` or `LOW`