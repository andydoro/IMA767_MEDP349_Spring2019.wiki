Midterm code (JavaScript):<br>
```cpp
forever(function () {
    light.showRing(
    `white black white green black black white black white black`
    )
    light.showAnimation(light.sparkleAnimation, 500)
})
```

Video documentation of midterm: [Link to Vimeo](https://vimeo.com/323342873)

Transcript of video (details on inspiration, design, code, etc.):

Hey, this is James. In this video, I am going to take you through my midterm project.<br>
<br>
What I have here is my take on glow in the dark stars. I have a cardboard box here covered in multi-surface paint and adorned with these glittery stars.<br>
<br>
The top of the box has two-star shapes cut out, allowing light from the inside of the box through.<br>
<br>
Inside the box is the Adafruit Circuit Playground Express, which is providing the light from ten NeoPixels. When it's dark, the light comes through the star shapes and projects those shapes onto a surface, like a ceiling.