
int ledDigitalOne[] = {9, 10, 11};

// 9 - RED
// 10 - GREEN
// 11- BLUE

 const boolean ON = LOW;
 const boolean OFF = HIGH;

 const boolean RED[] = {ON, OFF, OFF};
 const boolean GREEN[] = {OFF, ON, OFF};
 const boolean BLUE[] = {OFF, OFF, ON};
 const boolean YELLOW[] = {ON, ON, OFF};
 const boolean CYAN[] = {OFF, ON, ON};
 const boolean MAGENTA[] = {ON, OFF, ON};
 const boolean WHITE[] = {ON, ON, ON};
 const boolean BLACK[] = {OFF, OFF, OFF};


 const boolean* COLORS[] =
 {RED, GREEN, BLUE, YELLOW, CYAN, MAGENTA, WHITE, BLACK};


void setup() {
for(int i = 0; i < 3; i++) {
  // to move between the 3 output pins
  pinMode(ledDigitalOne[i], OUTPUT);
}
}

void loop() {
setColor(ledDigitalOne, CYAN);
}

void randomColor(){
  //to randomize the colors
  int rand = random(0; sizeof(COLORS) / 2);   //error message here
  setColor(ledDigitalOne, COLORS[rand]);
  delay(1000);
}


void setColor(int* led, const boolean* color) {
  for(int i = 0; i < 3; i++){
    digitalWrite(led[i], color[i]);
  }
}