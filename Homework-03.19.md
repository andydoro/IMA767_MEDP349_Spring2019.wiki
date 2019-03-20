**Midterm code (JavaScript):<br>**
```cpp
forever(function () {
    light.showRing(
    `white black white green black black white black white black`
    )
    light.showAnimation(light.sparkleAnimation, 500)
})
```

**Video documentation of midterm: [Link to Vimeo](https://vimeo.com/XXXXXX)**<br>
**_to be uploaded within the hour - James, 8:55 pm_**

**Transcript of video (details on inspiration, design, code, etc.):**<br>
_Hey, this is James. In this video, I am going to take you through my midterm project._<br>
<br>
_What I have here is my take on glow in the dark stars. I have a cardboard box here covered in multi-surface paint and adorned with these glittery stars._<br>
<br>
_The top of the box has two-star shapes cut out, allowing light from the inside of the box through._<br>
<br>
_Inside the box is the Adafruit Circuit Playground Express, which is providing the light from ten NeoPixels. When it's dark, the light comes through the star shapes and projects those shapes onto a surface, like a ceiling._<br>
<br>
_The inspiration for this came from the glow in the dark stars a lot of kids have in their room. My brother had these when I was younger but used adhesive to affix them to the ceiling, which I remember being a source of contention. Doing it this way allows for a similar effect that is not permanent, is mobile and could also be adjusted over time with different coding allowing different patterns or color combinations and so on._<br>
<br>
_It took me a little bit to decide on this as the final design. My original sketch had a painted mason jar with gaps from a stencil to allow the light to pass through. I switched from stars to leaves but ultimately came back to the stars for the final design. I came up with logistical concerns with the mason jar, namely the paint, the stencils, and the glass didn't mix well and resulted in something that just looked bad._<br>
<br>
_I also hadn't fully considered the depth of the jar created obstacles in putting the microcontroller and its power source inside and it couldn't be turned on and off easily._<br>
<br>
_That led me to shift to a simple cardboard box which took multi-surface paint easily, was easy to cut shapes out of to diffuse the light and could house the microcontroller without much concern. The depth and width are nearly perfect for fitting both in easily._<br>
<br>
_Touching on the microcontroller a little more, I chose the Circuit Playground Express for a few specific reasons._<br>
<br>
_The first thing that led me to it was the circular shape which was central in both the mason jar and the box. Using the Circuit Playground with the onboard NeoPixels gave me a lot of what I was looking for in terms of lighting in something small and easily workable._<br>
<br>
_The Express supports code from Adafruit's Make Code website, which allowed me to experiment with the programming of the microcontroller before I purchased it. The Circuit Playground Classic does not support it._<br>
<br>
_The code I have uploaded to the wiki is javascript, which MakeCode supports. You can also use Blocks, which is what I did, which gives you an intuitive user interface which offers up a virtual version of the board. From there, you can download a uf2 file which you can then drag and drop onto the device to upload the code._<br>
<br>
_The MakeCode site allowed me to make decisions on what lights should be on or off, what colors they should be and add a glittering animation. What I liked about this is that it allowed me to experiment and make sure I was choosing the right microcontroller before I committed to purchasing anything._<br>
<br>
_The one drawback was having all of the multiple lights on at once created a weird overlap in the star shape, making it look more abstract._<br>
<br>
_I turned some of the lights off so that there was a more distinct star shape displayed, but I need multiple lights on to get enough brightness._<br>
<br>
_In the end, I'm happy with what came together. I think it was a good exercise in thinking through how to solve a specific problem and my approach exposed me to a new microcontroller and a new IDE. I have these in my toolbox now for the second half of the class. I also have a light which is cool that I would use._<br>
<br>
_Hopefully, this video gives a good insight as to the decisions I made and why for this project. Thanks for watching._