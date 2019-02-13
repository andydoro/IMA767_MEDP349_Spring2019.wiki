Richard Lu | Intro to Physical Computing | 2/13/19 | Prof. Andy Doro

# Homework 2/13/19: 8-LED Animation
## Summary
This circuit consists of eight LEDs lined up in a sequence. The program animates these LEDs. There are three animations available through different functions.
![View of the completed circuit](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.13/images/board_view.jpg)

Here's a [video](https://www.youtube.com/watch?v=z9CWO7dfcO8&feature=youtu.be) documenting the process of creating the circuit.

## Materials
* Arduino
* Breadboard
* Jumper cables x 10
* 330 ohm resistors x 8
* LEDs x 8

Code: [found here (led animations.ino)](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/tree/master)

## Creating the circuit
![Sketch of the circuit](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.13/images/sketch.JPG)
[Sketch of the arduino/circuit]

### Step-by-step procedure
1. Power up the circuit by connecting* the 5V pin on the Arduino to the + line on the breadboard. Then connect the GND pin to the - line.
*Henceforth, all references to connecting without mention of the connecting party refer to connections made by a jumper cable.

2. Insert all 8 of the LEDs along the breadboard, with the longer pin at the top and the smaller pin in the row below. I recommend skipping one row between LEDs to make space for them.

3. Connect the LEDs’ longer pins to digital pins 2-9 on the Arduino. I recommend color-coding the jumper wires to provide visual distinction.

4. Using the 330 ohm resistors, connect the LEDs’ shorter pins to the ground line.

That’s it! The circuit is created.

### Programming the lights
I programmed three animations:
* `twoAtATime()`: pairs of LEDs lights up in order
 [gif of twoAtATime()]
* `alternate()`: every other LED lights up at the same time, alternating between even- and odd-numbered LEDs
 [gif of alternate()]
* `alternateInSequence()`: same as `alternate()`, except individual LEDs light up one after another instead of lighting at the same time
 [gif of alternateInSequence()]

The program can be found [here](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.13/ledanimations.ino). To use any function, simply find their statements in the `loop()` function and comment out the functions you don’t want to use, while keeping intact the function you would like to use.

(I also wanted to create a fourth one, `alternateAnalog()`, which would be identical to alternate(), except the light-up and dimming of the LEDs would be a gradual fade, rather than an instant blink. However, I soon found out that not all of the digital pins on the Arduino support analog outputs, so I had to abandon that idea. I kept the code in the file for future academic reference.)

## Running the program
Once the code is on, connect the Arduino to the computer’s USB port. Upload the code and the function that you activated (`twoAtATime()` by default) should be running.

![Finished circuit running the program](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/HW%202.13/images/top-down.jpg)

## Conclusions
This project was fairly straightforward because of its simplicity. For the most part, it introduced me to a basic workflow in working with Arduinos. Most my questions have to do with how to set up projects in a sustainable fashion. For instance: how reusable are resistors? What are effective ways of organizing the materials so they don’t splatter into a mess around the box?

I always felt like creative coding was challenging, so in this project, I think that coding continues to be one of my biggest challenges. I would like to use future projects as opportunities to design creative programs better and more efficiently. The biggest challenge is making sure that the code conveys a system that isn’t too specific to the project and can be reproduced for future projects. For instance, that includes using `for()` loops to allow for any number of statements, rather than writing out a specific number of statements by hand. It's difficult to map out the interactions between the code in that case, but I am sure it will be rewarding in the long run.
