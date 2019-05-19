I created this project as an extension of my midterm project, which was displaying light through organic materials, specifically mildly transparent shells that diffused the light. This project was still in the same shape, a cube, but I used wooden blocks and created a structure with gaps between each cube to give this anti-gravity appearance. Instead of having light diffused, it peeked through the gaps, looking like a closed structure with something of a mystery inside. 

The light came from an Adafruit Circuit Playground Express. Originally when planning out my final project I had intended to use a Nano Arduino and LED lights, and they were supposed to interact with the frequency of sound around it to produce different colored lighting depending on the set inputs. However, I ordered a Circuit Playground instead as it required me to buy fewer materials and was easier to work with given that I could create my code on Makecode and do test runs on the simulation they provide before I did them on the actual playground. 

My original idea was inspired by this project - https://create.arduino.cc/projecthub/najad/reactive-sound-color-changing-cube-fdf705?ref=platform&ref_id=424_trending___&offset=11
After trying a few different ways to make the lights interact with sound and even look at tutorials, it wasn’t coming out as I wanted it to. While I could make lights interact/turn on at the interaction with sound, making them interact with sounds at different frequencies was more difficult as I didn’t exactly know how to get the playground to pick up different frequencies and project light based on it – especially given that sounds move rather quickly. I then found someone else do a similar project using the accelerometer in the Circuit playground and this picked up the vibrations of its surroundings so when put on a flat surface, the vibrations from music or something else playing on that table would be picked up and translated into light. The accelerometer can sense tilt, gravity, motion, and taps. In this case the vibrations from the speaker were picked up by the x, y, and z-axis of the playground and each of them was assigned to either the red, green, or blue neopixels. I set the range from 0 to 9.

![Image1](https://github.com/nashiya1/pics/issues/1)


![Image1](https://www.google.com/search?q=adafruit&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiGjde8uKbiAhWMTd8KHYU2Dg4Q_AUIEygA&biw=1158&bih=549#imgrc=i4abdFYSdt8xPM:)




I was interested in doing this project because as stated prior, I was interested in seeing a visual representation of sound. Typically, when we visualize sound we picture audio waves. I wanted to see how light could present different ranges of sounds. There is a video attached below of my Circuit Playground after I coded it. Unfortunately, my presentation didn’t look as polished as I wished due to not being able to get my hands on transparent acrylic sticks but I improvised with chopsticks in the end. My vision was to have the light look almost mystical coming from the core of the cube. 

https://drive.google.com/file/d/1lApLUKO09CUBoa1Ew4pCvUYeWrd7SVsS/view?usp=sharing
