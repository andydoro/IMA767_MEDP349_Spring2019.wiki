Richard Lu | Intro to Physical Computing | 2/20/19 | Prof. Andy Door

# Midterm idea
Every morning when I wake up, I find myself in a dark room. Since middle school, I've lived in the only bedroom in my house without a view--it faces the brick wall of another house. Even when I briefly lived in a college dorm, my room faced faced the wall of a hospital. It's a little depressing to live blocked off from natural light. For my midterm, I'd like to create a wall light or lamp that provides natural lighting to my room. Studies show that natural sunlight helps people wake up in the morning and also improves people's moods compared to poor or artificial lighting. The lighting would generally match whatever light is outside--for instance, on a sunny morning, the light may turn a warm yellow, whereas towards dusk, it would be blue. This would require some kind of input. I'm deciding between some kind of physical light sensor or code that scrapes data from weather forecasting websites. As for the light panel, it will likely be an EL panel, though I will also consider options that are less noisy.

![Midterm sketch](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.20/images/midtermsketch.jpg)

# HW - tone

## Summary
Plays a melody; lights up an LED to that melody.
![](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.20/images/tone.jpg)

[Video](https://www.youtube.com/watch?v=3HG04vJhWPI)

## Materials/circuit
* Buzzer, connected to digital pin 8 
* RGB LED connected to digital pins 9, 10, and 11.

[Code](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.20/tone_melody.ino)

## Programming the melody
All of the pitches used in the melody are taken from [the pitches.h file](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.20/pitches.h) provided by the [pitches.h file provided by the official Arduino tutorial](https://www.arduino.cc/en/Tutorial/ToneMelody?from=Tutorial.Tone).

I used a two-dimensional array to hold both each individual note in the melody and the duration of that note. The program loops through the array, playing each note as a tone on the buzzer at the proper duration.

In addition, the LED will alternate colors with every note. This is done by passing the current loop value through an if/else statement that asks whether the value is even or odd, then adjusting the light value depending on the result.