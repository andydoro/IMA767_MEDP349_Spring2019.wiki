Documentation of Final Project 
Physical Computing 
May 2019
Cynthia Groya

This project started developing in my head right after the mid-term project was completed. I knew that I wanted to do something that incorporated concepts from EM1 with interactive sound and light, and I wanted there to be an educational aspect referencing the social justice/civil rights history of our country. I wasn’t quite sure what that looked like, so I started scouting around on different sites looking at interactive art/light projects. 



Around the same time, I started  layering some images for an experimental project I was working on and I related the layering to our history. One of those layered images was from a blues performance I’d videotaped. So the idea of incorporating blues in the interactive image started developing. I just had to figure out how to pull it together… and make it work! I knew I wanted to image to be backlit, so motion-sensitive lights had to be a part of it. For the interactive music component, I wasn’t quite sure…
 
What is it? What does it do?

So, my project developed into an interactive Bluesy Mood Board. The deeply saturated translucent layered Blues/Civil rights image sits on top of a light box composed of eight motion-sensitive soldered modules of eight large blue LED lights each. Waving your hand over the light box image activates the lights which are filtered by a frosted plastic panel that sits beneath the translucent image. Touching any of the eleven painted lines that cross the image activates a blues song, many of which inspired or were inspired by, the Civil Rights movement.
 

How does it work? 

I found the motion-sensitive lights I wanted for my project offered by the open-source Octolively LED modules soldering kits. (Octolively open-source documentation at http://wiki.evilmadscience.com/Octolively)  The Octolively open-source soldering kit features motion-sensitive LED lights that can be customized to activate in waves in response to the motion of a hand. (A diagram of the board’s electrical schematic is pictured in the attached file). Each module features 8 Ultrabright 10 mm OD, with wide viewing-angle diffused lens LEDs for a total of 64 LED lights, 8 of which are warm white and 56 that are blue. There are 8 near-infrared proximity detector sensors on each module with an active sensor range of 10 cm and an unlimited passive sensor range (for detection of light and shadows). The input voltage for each module is 5 V DC, regulated. Current requirement is 200 mA capacity per panel. Only one regulated 5V DC power source is required if boards (up to eight) are connected in the same direction. Input power source: 2.1 x 5.5 mm jack (standard). User input: Single tactile button switch.

Each Kit comes with a pre-programmed ATmega164A Microcontroller for stand-alone operation. 

Clock source: 8 MHz internal RC (standard). Optional clock sources: location provided for 16 MHz crystal or 3-pin ceramic resonator. Programming interface: Standard 6-pin AVR ISP (ICSP/SPI). Edge-connector network.


What worked well?   Surprisingly, even though each module had 81 components that had to be soldered in place, eight out of the nine modules I soldered worked perfectly. I’m still trying to figure out why one module is not working. (My multimeter says everything is getting power). The Bare Conductive paint I used to create touch sensors for the music I programmed into the Bare Conductive Touch Board was also very effective. The deep, glass-topped frame that I got to house the lights and the Duraclear photo image was also a good vehicle for the project. I was also pleased with the Touch Board. It was pretty easy to upload the MP3 blues songs I downloaded onto the Touch Board using the software provided by Bare Conductive.

 What didn't work well? What you would do differently?:   I wasn’t completely satisfied with the Duraclear image through which the motion-sensitive lights passed. I finally found a frosted white semi-translucent surface that provides a more even glow under the photo montage image after the final presentation of my project in class. I was also not completely satisfied with the alligator clips attached to the edges of the image. They’re clunky and distract from the aesthetics of the project rather than add the techy feel I was trying to achieve. I’m working on a way to extend the bare conductive paint lines instead of using the alligator clips. Also, since my plan is to mount the Blues Board on the wall, I need to find a way to compactly house the touch board, power source and speaker near or on the Blues Board. And finally, I want to do some editing to the sound tracks to include artist and location information to map the location of the Blues on the Board.

Music included on Touch Board and Birthplace of Artist:

Track0  Brian Owens and Thomas Owens  - A Change is Gonna Come
		Sam Cooke first made this song famous 
		Brian Owens is from Ferguson, MO

Track 1 Amy Winehouse - Back to Black
		Amy was born September 14 in Enfield, United Kingdom in 1983 and died at 27 				years old on July 23, 2011 in London

Track 2 BB King - The Thrill is Gone
		Was born in Itta Bena, MS on September 16, 1925. Considered Indianola his 				home. Died on May 14, 2015

Track 3 Billie Holiday - Don’t Explain
		Was born in Philadelphia, PA on April 7, 1915. Died July 17, 1959


Track 4 Gary Clark Jr. - 12 Bar Blues
		Was born in Austin, TX February 15, 1984


Track 5 John Coltrane - Naima
		Was born in Hamlet, NC on September 23, 1926. Died July 17, 1967

Track 6 Miles Davis - Ascenseur pour l'échafaud - Lift to the Gallows
		Was born in Alton, IL on May 26, 1926, Died September 28, 1991

Track 8 - Johnny Lee Hooker - Hard Times
		 Born in Clarksdale (some say Tutwiler), Mississippi on August 22, 1917

Track 9 - Nina Simone - Black Is The Color Of My True Love's Hair
		Born on February 21, 1933, in Tryon, North Carolina, Died: April 21, 2003 (aged 				70); Carry-le-Rouet, France

Track 10 - Otis Tayler- Resurrection Blues
		Born: July 30, 1948 (age 70) in Chicago, IL

Track 11 - Tom Waits - Tom Traubert's Blues (Four Sheets to the Wind in Copenhagen)
		Was born in Pomona, CA on December 7, 1949


Track 7 - Miles Davis & John Coltrane - Kind of Blue
Future directions   This project inspired so many thoughts for other projects. More interactivity involving touch, sound, art, lights… and history. I want to get the human body more involved in my next interactive project, perhaps an interactive sculpture project. I’m working on some ideas… 

Here's a link to the documentation and integrated photographs: https://www.dropbox.com/s/4v7pwqkzlyotwhh/Documentation%20Final%20Project%20Physical%20Computing.pages?dl=0
 (tap on the arrow in "The Blues Board in Operation" image to activate the video.)

In addition, here are some sketches of the way I configured the map for the conductive paint and hook-up of the alligator clips. 

https://www.dropbox.com/sh/997zxc1o5gbhtkb/AABdi0zT6PmpGE8_U5RrBFAXa?dl=0 
