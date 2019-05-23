```cpp
int bluePin = 9;
int greenPin = 10;
int redPin = 11;
int blueVal;
int greenVal;
int redVal;

void setup() {

  pinMode(bluePin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(redPin, OUTPUT);
  digitalWrite(bluePin, HIGH);
  digitalWrite(greenPin, HIGH);
  digitalWrite(redPin, HIGH);
}


void loop() {
 
  int redVal = 255;
  int blueVal = 0;
  int greenVal = 0;
  for( int i = 0 ; i < 255 ; i += 1 ){
    greenVal += 1;
    redVal -= 1;
    analogWrite( greenPin, 255 - greenVal );
    analogWrite( redPin, 255 - redVal );

    delay(15);
  }
 
  redVal = 0;
  blueVal = 0;
  greenVal = 255;
  for( int i = 0 ; i < 255 ; i += 1 ){
    blueVal += 1;
    greenVal -= 1;
    analogWrite( bluePin, 255 - blueVal );
    analogWrite( greenPin, 255 - greenVal );

    delay(15);
  }
 
  redVal = 0;
  blueVal = 255;
  greenVal = 0;
  for( int i = 0 ; i < 255 ; i += 1 ){
    redVal += 1;
    blueVal -= 1;
    analogWrite( redPin, 255 - redVal );
    analogWrite( bluePin, 255 - blueVal );

    delay(15);
  }
}
```

For my midterm, I'd like to create a lamp that plays with diffusing light. There are two things I have in mind particularly, not to recreate, but as inspiration I suppose. One was the star constellation projector where there were glass covers with paint, shielding light in the middle and giving off the projections. The other thing I have in mind is this chime I used to have in my living room when I was younger - it was made of capiz shells and I used to love how the light would hit it/reflect on it. My overall rough idea for what I want to do for the midterm is kind of a combination of both, I want to have a closed structure with the light in the middle like the projector and I want to make this structure using capiz shells. If the material will allow, I hope to make holes in the shells so that the light may shine through them as well - if not I still expect that the light will look nice through the shells. 