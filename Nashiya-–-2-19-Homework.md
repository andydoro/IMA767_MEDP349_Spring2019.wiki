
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