My final project is a wearable emotion tracker called "Heart on a Sleeve." Here is a video of the project in action: https://youtu.be/WonkIAPSHD8

## Background
“Heart on a Sleeve” is a wearable emotion tracker that lets others know how someone is feeling at any point in time. It consists of two screens attached to the outside of a sleeve and two controls (a button and a slide potentiometer) attached to the other side. The user sets how they are feeling; that feeling is displayed as a face on the smaller screen. They then press a button that lights a pixel on the larger screen. The density of pixels on the larger screen represents every time the user has recorded their emotion; the more “full” their heart, the more full the screen.

“Heart on a Sleeve” takes the 21st-century vision of a digital wearable product and imbues it with the unquantifiable question of emotional life. Technology has created ways to make our emotional expression more efficient. With social media, every statement is made with the awareness that it will be judged and rewarded accordingly in numbers: by the algorithms that choose to elevate or hide the post in people’s feeds, and by the notifications of likes, reactions, comments, and shares that provide instant emotional gratification. Wearable technology quantifies our daily physical expression in miles walked or average heart rate, assigning the pleasure of data to seemingly mundane activity.

By having the wearer present their emotional state outwardly, “Heart on a Sleeve” does two things. Firstly, it asks the wearer if they shall present their most honest and vulnerable self, one that is connected to their physical body, rather than hidden behind a game of likes and comments. This can be an uncomfortable experience, for technology often lubricates and protects our egos from awkward social experiences where our true feelings don’t match up with our outward expression. Secondly, it encourages the user to be more in touch with their emotions. Using the emotion tracker function, the large screen shows how “full” the user’s heart is; that is, how often they have made the effort to check in with their own emotional state at various points in the day. This directly contrasts with the model of instant gratification and short-term fulfillment that social media websites encourage their users to follow.

## Circuit
* Button connected to digital pin 5 via 10K resistor
* Slide potentiometer connected to analog pin 0
* Large 16x24 LED (HT1632)
** Data connected to digital pin 2
** Write connected to digital pin 3
** CS connected to digital pin 4
* Small 8x8 LED
** Data connected to digital pin 12
** Write connected to digital pin 11
** CS connected to digital pin 10
## Materials used
* Knee pad x1
* Rubber bands x2
* Zip ties x2
* Sew-on Velcro pads x4

## Code
The [project code](https://github.com/rxnaij/Intro-to-Physical-Computing-Projects/blob/master/Final/final.ino) was written in Arduino's native code.
```
// Small LED initialize
#include "LedControl.h"
#include "binary.h"

// Connect to data pins 12 (Data), 11 (Write), 10 (CS)
LedControl small = LedControl(12, 11, 10, 1);

unsigned long delayTime = 1000;

// Small LED face states
byte happy[8] = {B00111100,B01000010,B10100101,B10000001,B10100101,B10011001,B01000010,B00111100};
byte satisfied[8] = {B00111100,B01000010,B10100101,B10000001,B10100001,B10011101,B01000010,B00111100};
byte neutral[8] = {B00111100, B01000010,B10100101,B10000001,B10111101,B10000001,B01000010,B00111100};
byte dissatisfied[8] = {B00111100,B01000010,B10100101,B10000001,B10111001,B10000101,B01000010,B00111100};
byte sad[8] = {B00111100,B01000010,B10100101,B10000001,B10011001,B10100101,B01000010,B00111100};

// Large LED initialize
#include "Adafruit_HT1632.h"
#include "Adafruit_GFX.h"

// Connect to data pins 2 (Data), 3 (Write), 4 (CS)
#define HT_DATA 2
#define HT_WR   3
#define HT_CS   4
Adafruit_HT1632LEDMatrix matrix = Adafruit_HT1632LEDMatrix(HT_DATA, HT_WR, HT_CS);

// Large LED data
int grid[16][24][1];
int currentX;
int currentY;
int type;

// Control initialize
int potPin = A0; // Potentiometer in analog pin A0
int button = 5;  // Button in data pin 5
int buttonState;

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);

  // Initialize Small LED
  small.shutdown(0, false);
  small.setIntensity(0, 8);
  small.clearDisplay(0);

  // Initialize Large LED
  currentX = 0;
  currentY = 0;
  matrix.begin(ADA_HT1632_COMMON_16NMOS);
  matrix.fillScreen();
  delay(500);
  matrix.clearScreen();
  matrix.setTextWrap(false);

  // Initialize controls
  pinMode(button, INPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  // Takes the potentiometer reading and displays the corresponding face on the screen
  int reading = analogRead(potPin); // assigns potentiometer input to reading
  int faceVal = drawFaces(reading); // assigns face value to faceVal; displays face
  displayMood(faceVal); // display accumulated mood pixels
}

// Displays a face on the small LED
// reading: potentiometer value set by user
int drawFaces(int reading){
  int face = map(reading, 0, 1023, 0, 5);
  if (face == 0) {
    for (int i = 0; i < 8; i++) {
      small.setRow(0, i, happy[i]);
    }
  } else if (face == 1) {
     for (int i = 0; i < 8; i++) {
       small.setRow(0, i, satisfied[i]);
     }
  } else if (face == 2) {
    for (int i = 0; i < 8; i++) {
      small.setRow(0, i, neutral[i]);
    }
  } else if (face == 3) { 
    for (int i = 0; i < 8; i++) {
      small.setRow(0, i, dissatisfied[i]);
    }
  } else if (face == 4) { 
    for (int i = 0; i < 8; i++) {
      small.setRow(0, i, sad[i]);
    }
  }
  return face;
}

// Display mood pixels, adds mood pixels when button is pushed
void displayMood(int val) {
    matrix.setRotation(0);
    matrix.setCursor(0, 0);

  // read the state of the pushbutton value:
    buttonState = digitalRead(button);
  
    // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
    if (buttonState == HIGH) {
      // redraws existing pixels
      for (int i = 0; i < currentX; i++) {
        for (int j = 0; j < currentY; j++) {
          matrix.drawPixel(i, j, 1);
        }
      }
      // draws newest pixel
      matrix.drawPixel(currentX, currentY, 1);
      grid[currentX][currentY][0] = val;
      currentY = currentY + 1; // advances to next pixel
      // end of line: advances to next line
      if (currentY > 23) {
        currentX = currentX + 1;
        currentY = 0;
      }
    }
    matrix.writeScreen();
    delay(1000);
}
```

## Process
From the first stages of the brainstorming process, I knew that I wanted to create some sort of emotion-tracking wearable. In these early sketches, the wearable took many forms, including a wrist bracelet and a necklace.
![sketch-1](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/sketch-1.jpg)

Once I settled on interpreting the idea through a "heart on a sleeve," I decided it made most sense to create an arm-mounted wearable. I wrote down a list of the necessary materials and sketched out what the construction would look like in the finished product.
![sketch-2](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/sketch-2.jpg)

Creating the sleeve went through many iterations. As shown in the image below, I had originally cut out a portion of a sleeve from an old shirt. I tried to sew Velcro straps to the sleeves to attach the various components to, including the screens and the Arduino.

However, the sleeve turned out to be rather weak. It was made of a light cotton, which was stretchy enough to fit around my arm but not strong enough to hold the components. Instead of the sleeve, I decided to use a knee pad I had lying around, which was made of a thicker material and far stronger.
![progress-4](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/progress-4.jpg)

To program the LED screens, I had to learn my way around a few libraries. The smaller 8x8 LED uses a library called LEDControl and the larger 16x32 LED uses two libraries called Adafruit_HT1632 and Adafruit_GFX. Once I had made all the connections and gotten both running, coding the animations was relatively simple.

Until, that is, I learned that the 16x32 LED did not function properly on its own. As it turns out, the LED is designed to be used with several other 16x32 LEDs daisy-chained together--that is, with several smaller screens working together to project a single image. This meant that there were a number of visual errors, for example, a string of text would wrap across half of the screen instead of stretching across the entire screen. As a result, I was limited in what I could do with the large screen.

![coding prototype](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/progress-1.jpg)
![coding prototype](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/progress-3.jpg)

The smaller screen was much more straightforward, and coding the faces was fairly simple. The facial expression changes smoothly depending on the value of the slide potentiometer.

![progress-2](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/progress-2.jpg)

When putting together the final product, I decided against the original plan of sewing Velcro straps to the armband because the sewing process proved too cumbersome (and I may or may not just be bad at sewing). Also, I couldn't find a good way to attach the different components to the Velcro straps--tape was generally too weak and zipties were difficult to keep in place. In the end, I mainly relied on rubber bands to hold all of the components in place. It proved to be the best solution because they hold everything tightly in place, requiring minimal extra effort.

![](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/progress-5.jpg)
![](https://raw.githubusercontent.com/rxnaij/Intro-to-Physical-Computing-Projects/master/Final/images/progress-6.jpg)