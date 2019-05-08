_The documentation below details the functionality of my final project, along with inspirations that shaped it and the steps taken to arrive at this state. In addition to the documentation below, I've detailed some of the development of this project across the homework from April 9th to April 30th, located on this wiki. Some of the material here repeats previous updates. Sketches, photographs, audio and video examples, etc. are located below the text._<br>
<br>
**What is it? What does it do?:**
<br>
<br>
My final interactive 12” x 12” wooden frame covered in strips of a cassette tape with recordings of different unfinished/incomplete compositions of mine. The audio on these cassette strips is played back using a “scratch box,” essentially a tape playback head soldiered onto a 1/4” audio jack. When the tape head moves across the cassette tape, a sound generates, not dissimilar to DJ turntable scratching.
<br>
<br>
The canvas (or canvases, as I've produced two different types) alone can function as a piece of visual art but is meant to act as an interactive art piece; meant to be played. Visually, I’m drawing inspiration (to a degree) from Peter Saville’s cover artwork for New Order’s 2015 album “Music Complete.” Functionally, canvas and cassette playback are inspired by the artist ::vtol:: and his [“prz-10”](http://vtol.cc/filter/works/pzr-10) project. The project also makes extensive use of David Erik Nelson’s [Scratchbox](https://makezine.com/projects/turn-old-walkman-scratchbox/) as the tool to interact with the canvas. The difference in design is using the Scratchbox as the playback tool, versus an Arduino robot, asking the user to more directly interact with the canvas, at less of a remove. I'm also using my own recorded works as the content for the cassette strips, while I believe ::vtol:: is repurposing old retail cassette tapes.
<br>
<br>
My target audience is people who are interested in the convergence of traditional art (canvas on a wall) and those who are interested in new forms of interactive media, especially those interested in sound. I'm interested in new and novel ways of presenting music. 
<br>
<br>
I've been drawing inspiration recently from tape-based artists like Amulets, BlankFor.ms, Gemini Horror, Jogging House, and William Basinski. By incorporating their influence into this canvas, I'm hoping to find an outlet for fragments of music I've created over the years that are otherwise collecting (digital) dust on old hard drives.
<br>
<br>
**How does it work?:**
<br>
<br>
As stated above, the tape head generates sound by being moved across a cassette tape strip, using the Scratchbox project as a playback tool. The Scratchbox functions by connecting a tape head to a 1/4" audio jack. The design of the Scratchbox provided the biggest challenges, which I've detailed below in the _What didn't work well? What you would do differently?_ section. 
<br>
<br>
The Scratchbox works by running out from the 1/4" audio jack over an instrument cable into a passive (read: no power) Direct Box (or DI). The DI runs XLR out into an audio interface, set at an instrument level signal with phantom power on (+48v), emulating an active DI. This setup is a workaround for a weak cassette single and a lack of a proper pre-amp, also detailed below in the _What didn't work well? What you would do differently?_ section. Despite this roundabout process, the setup allows me to apply digital signal processing to the sound in Pro Tools, adding reverb, delay, compression, etc.
<br>
<br>
The cassette tape itself is on a 12" x 12" canvas. I made two versions of this canvas, for reasons outlined below in the _What didn't work well? What you would do differently?_ section. The first features the tape glued down to the fabric, using a simple glue stick, with Scotch tape on the back to reinforce the tension of the tape. The second has the fabric (and the glue) removed, only holding the tape in place and creating tension with Scotch tape on the back of the canvas.
**What still needs to be done?:**
<br>
<br>
More details are below in the _What didn't work well? What you would do differently?_ section, but the Scratchbox should have permanent housing. The second canvas would be sanded and painted. Finally, having a dedicated preamp and improving the interaction between tape head and cassette tape would be ideal.
<br>
<br>
**What worked well?**
<br>
<br>
The general functionality of tape head meets canvas I thought was effective. There's a tactile nature to playing with the device that I was hoping to achieve, which I think I did. Despite the setbacks that I outlined below, there are some nice sounds created when using this in tandem with effects like delay, reverb, and distortion. It works well as a sound design tool.
<br>
<br>
**What didn't work well? What you would do differently?:**
<br>
<br>
I encountered some issues in my Scratchbox design. My drill's chuck key is missing, meaning I was not able to change drill bits and get through an Altoids box. Instead, the wiring is currently exposed, but I have glued plastic guitar picks to either side of the tape head, allowing the user to precisely hold the tape head and move it without introducing the same kind of noise produced with human skin making direct contact with the head. I tried a few different housings for the Scratchbox, but I was ultimately unsatisfied with all of them. Ideally, any future version would be enclosed. 
<br>
<br>
There is also the workaround for the preamp, detailed above in the _How Does It Work?_ section. The setup is cumbersome and especially limiting in my use of Pro Tools. I only have this set up as a result of my previous time in a band and engineering but isn't feasible for an average user. I should have either built a preamp in between the tape head and the 1/4" jack in the Scratchbox or had a dedicated preamp or active DI. By the time I understood the issue, I could not either that both a) fit my needs and b) was not unreasonably expensive at this time.
<br>
<br>
The biggest upset is that I thought the sounds on the cassette tape would be more discernable as distinct sounds, but this did not happen. My first canvas had tape glued directly to a fabric canvas. When part of the tape came loose but still had tension, the sound changed into something slightly more distinct. 
<br>
<br>
I tried to create a second canvas using only tension, stretching the tape across a frame with the fabric removed and taping it down in the back. While the sound was slightly different, it never quite achieved the full audibility of what was actually on the tape that I wanted. I still don't know how to achieve this. The second canvas was also completed quickly to make the final deadline. The frame, in the future, should be sanded and painted.
<br>
<br>
**Future directions**
<br>
<br>
I would love to see the device streamlined, with greater functionality, fixing the issues outlined above. I feel these fixes would make the project more mobile. ::vtol::'s project utilized a Bluetooth system with a loudspeaker, which would be a nice kind of addition to this project.  Connectivity to other microcontrollers to store, manipulate, and playback sound would be something I'd explore if moving the project into next steps.
<br>
<br>
**Photographs**
<br>
<br>
![](https://i.imgur.com/CVEwP9r.jpg)
![](https://i.imgur.com/ayimR0T.jpg)
![](https://i.imgur.com/WI8Uh4X.jpg)
_Sketches of the original design and notes (04.23.2019)_
<br>
<br>
![](https://i.imgur.com/H3r1yim.jpg)
_Original player from which tapehead was pulled (04.23.2019)_
<br>
<br>
![](https://i.imgur.com/kv2BKyx.jpg)
_Tapehead removed from deck (04.23.2019)_
<br>
<br>
![](https://i.imgur.com/fyrNCuT.jpg)
_Tapehead connected to a 1/4" audio jack via alligator clips for demoing. The jack is connected to a small amplifier via an instrument cable (04.23.2019)_
<br>
<br>
![](https://i.imgur.com/C3MWuCc.jpg)
_Closer look at tapehead with clips (04.23.2019)_
<br>
<br>
![](https://i.imgur.com/6Hc1U17.jpg)
_Closer look at amplifier (04.23.2019)_
<br>
<br>
![](https://i.imgur.com/EEQRC58.jpg)
_One of the original wires disconnected from the tape head, requiring new connections (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/pIQxtfN.jpg)
_Cutting new wiring (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/10DTZaU.jpg)
_Testing new wiring (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/MlElt9d.jpg)
_Tapehead soldered onto 1/4" jack, version 1 (this would later be redone for longer length) (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/X5dXNoM.jpg)
_Another view of the soldered Scratchbox (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/SAzT9qA.jpg)
_Preparing music for the cassette tape in Pro Tools (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/AKzPS9M.png)
_Preparing music for the cassette tape in an old version of Reason on an old Windows machine (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/hqHxoVW.jpg)
![](https://i.imgur.com/Ag9DNW9.jpg)
_45 minutes of assorted pieces of music compiled (approx. 46). The file was recorded onto a 45 minute side of tape and the repeated on the B side. The cassette tape was then be cut at random and affixed to the canvas, with the intent of not knowing what bits and pieces will end up where (04.24.2019)_
<br>
<br>
![](https://i.imgur.com/XbhhcTD.jpg)
![](https://i.imgur.com/UcDrhRn.jpg)
_Transfering music to cassette. This was an initial attempt that went unused, as the PocketStudio yeiled undeserable results for this project (04.25.2019)_
<br>
<br>
![](https://i.imgur.com/s7djK1S.jpg)
![](https://i.imgur.com/SeSONiQ.jpg)
_The original canvas being prepared (05.01.2019)_
<br>
<br>
![](https://i.imgur.com/zXSWGG3.jpg)
![](https://i.imgur.com/q8jLuxx.jpg)
_The second canvas being prepared (05.06.2019)_
<br>
<br>
![](https://i.imgur.com/qH89x0F.jpg)
![](https://i.imgur.com/aNM4GGa.jpg)
![](https://i.imgur.com/ux7ZNqH.jpg)
![](https://i.imgur.com/r0SJbbP.jpg)
_Setup of the current Scratchbox design, featuring a thumbpick and a cut up guitar pick glued to either side of the tape head (05.06.2019)_
<br>
<br>
![](https://i.imgur.com/G38LNTH.jpg)
_Unused Scratchbox housings (05.07.2019)_
<br>
<br>
![](https://i.imgur.com/rmfrvN7.jpg)
_Sketch of the current setup of the canvas, Scratchbox and connections (05.07.2019)_
<br>
<br>
![](https://i.imgur.com/9cAe44y.jpg)
![](https://i.imgur.com/fUiJsTB.jpg)
![](https://i.imgur.com/yHB55If.jpg)
_Photos of the cassette deck that was used for the transfer (05.07.2019)_
<br>
<br>
**Videos**
<br>
<br>
**[Video demo of early scratchbox functionality using an expired debit card (04.23.2019)](https://vimeo.com/332128310)**
<br>
<br>
**[Video demo of current Scratchbox configuration with second canvas (05.07.2019)](https://vimeo.com/334805456)**
<br>
<br>
**[Video demo of current Scratchbox configuration with original canvas (05.07.2019)](https://vimeo.com/334805538)**
<br>
<br>
**Audio**
<br>
<br>
**[An audio sample on SoundCloud of the Scratchbox/canvas functionality (05.01.2019)](https://soundcloud.com/jameskeoghmusic/scratchbox-test/s-0j59i)**