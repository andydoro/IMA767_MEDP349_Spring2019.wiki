What is it? What does it do?: 

My final project is an interactive snowglobe. When you shake the snowglobe a song plays and lights flash to the beat of the song.

My target audience is people who are interested in collecting snowglobes and are fans of the TV show Game of Thrones 

I drew inspiration from this: https://www.youtube.com/watch?v=sYFIDvd1HEE

How does it work?: 

It works with a circuit playground express and a wireless battery. I constructed the code on Make Code and designed it so that when you shake the globe the magic beings. 

What worked well? 

The code worked well at first. It was loud and sounded great. The lights are bright and the shake function worked amazingly. However, for some odd reason, the sound on the circuit playground is very low and I didn't change anything to my code. The battery is charged and I even tried two different circuit playgrounds. 

What didn't work well? What you would do differently?: 

Honestly, the most annoying part was dealing with glue and water. I had to buy another globe because I bought some snow for snowglobes but the snow got sticky and messed up the first globe. I went with buying glitter the second time and distilled water. Also the first time I glued the centerpiece it fell off so that was a nightmare. I also had to glue the bottom of the globe to prevent water from leaking. 

Some photos

![](https://i.postimg.cc/Kz46vNNC/CPE.jpg)
![](https://i.postimg.cc/CMq2Pd6C/Wireless-Batt.jpg)
![](https://i.postimg.cc/wBrWFdXb/Snow-Globe.jpg)
![](https://i.postimg.cc/kGpw2SHD/Screen-Shot-2019-05-07-at-11-11-45-PM.png)
![](https://i.postimg.cc/BZYm7Wvs/Screen-Shot-2019-05-07-at-11-11-55-PM.png)
![](https://i.postimg.cc/ZRNQtVsj/Screen-Shot-2019-05-07-at-10-47-20-PM.png)
![](https://i.postimg.cc/KjyHZBdb/Screen-Shot-2019-05-07-at-10-47-28-PM.png)
![](https://i.postimg.cc/Fzgn114L/Screen-Shot-2019-05-07-at-10-47-36-PM.png)

Videos

[Shake Function](https://www.youtube.com/watch?v=DoTabYSKYaw)
<br>
[Last Update](https://www.youtube.com/watch?v=-ExTCMcr9EI&feature=youtu.be)
<br>
[Final](https://www.youtube.com/watch?v=rDWBNGYQ7Cw&feature=youtu.be)

Code

```cpp
input.onGesture(Gesture.Shake, function () {
    light.setBrightness(255)
    light.setAll(0xff0000)
    music.setVolume(255)
    music.playTone(392, music.beat(BeatFraction.Double))
    light.setAll(0xffff00)
    music.playTone(262, music.beat(BeatFraction.Double))
    light.setAll(0x999999)
    music.playTone(311, music.beat(BeatFraction.Quarter))
    light.setAll(0x00ffff)
    music.playTone(349, music.beat(BeatFraction.Quarter))
    light.setAll(0xff8000)
    music.playTone(392, music.beat(BeatFraction.Whole))
    light.setAll(0x0000ff)
    music.playTone(262, music.beat(BeatFraction.Double))
    light.setAll(0x7f00ff)
    music.playTone(311, music.beat(BeatFraction.Half))
    light.setAll(0x65471f)
    music.playTone(349, music.beat(BeatFraction.Half))
    light.setAll(0xffff00)
    music.playTone(294, music.beat(BeatFraction.Whole))
    light.setAll(0xff0000)
    music.playTone(196, music.beat(BeatFraction.Whole))
    light.setAll(0xff8000)
    music.playTone(233, music.beat(BeatFraction.Half))
    light.setAll(0x7f00ff)
    music.playTone(262, music.beat(BeatFraction.Half))
    light.setAll(0x999999)
    music.playTone(294, music.beat(BeatFraction.Whole))
    light.setAll(0x00ffff)
    music.playTone(196, music.beat(BeatFraction.Whole))
    light.setAll(0x65471f)
    music.playTone(233, music.beat(BeatFraction.Half))
    light.setAll(0x0000ff)
    music.playTone(262, music.beat(BeatFraction.Half))
    light.setAll(0xffff00)
    music.playTone(294, music.beat(BeatFraction.Whole))
    light.setAll(0x65471f)
    music.playTone(196, music.beat(BeatFraction.Whole))
    light.setAll(0xff8000)
    music.playTone(233, music.beat(BeatFraction.Half))
    light.setAll(0xff0000)
    music.playTone(262, music.beat(BeatFraction.Half))
    light.setAll(0x999999)
    music.playTone(294, music.beat(BeatFraction.Whole))
    light.setAll(0x00ffff)
    music.playTone(196, music.beat(BeatFraction.Whole))
    light.setAll(0x0000ff)
    music.playTone(233, music.beat(BeatFraction.Half))
    light.setAll(0x65471f)
    music.playTone(262, music.beat(BeatFraction.Half))
    light.setAll(0xff8000)
    music.playTone(349, music.beat(BeatFraction.Double))
    light.setAll(0x7f00ff)
    music.playTone(233, music.beat(BeatFraction.Double))
    light.setAll(0xff0000)
    music.playTone(311, music.beat(BeatFraction.Quarter))
    light.setAll(0xffff00)
    music.playTone(294, music.beat(BeatFraction.Quarter))
    light.setAll(0x00ffff)
    music.playTone(349, music.beat(BeatFraction.Whole))
    light.setAll(0x999999)
    music.playTone(233, music.beat(BeatFraction.Double))
    light.setAll(0x65471f)
    music.playTone(311, music.beat(BeatFraction.Quarter))
    light.setAll(0x0000ff)
    music.playTone(294, music.beat(BeatFraction.Quarter))
    light.setAll(0x7f00ff)
    music.playTone(262, music.beat(BeatFraction.Whole))
    light.setAll(0xff8000)
    music.stopAllSounds()
    light.clear()
})