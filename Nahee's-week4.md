For this assignment, I tried to use AnalogWrite to make relayed turn-on and off LED light array.
Video is [here](https://youtu.be/FwhXwAkx5Hc)

`int led;  
int brightness;

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  pinMode(led, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A5);

  if (sensorValue >= 0 && sensorValue <= 128){
    led = 3;
    brightness = map(sensorValue, 0, 128, 0, 255);
  }else if (sensorValue > 128 && sensorValue <= 256){
    led = 4;
    brightness = map(sensorValue, 128, 256, 0, 255);
  }else if (sensorValue > 256 && sensorValue <= 384){
    led = 5;
    brightness = map(sensorValue, 256, 384, 0, 255);
  }else if (sensorValue >= 384 && sensorValue <= 512){
    led = 6;
    brightness = map(sensorValue, 384, 512, 0, 255);
  }else if (sensorValue >= 512 && sensorValue <= 640){
    led = 9;
    brightness = map(sensorValue, 512, 640, 0, 255);
  }else if (sensorValue >= 640 && sensorValue <= 768){
    led = 10;
    brightness = map(sensorValue, 640, 768, 0, 255);
  }else if (sensorValue >= 768 && sensorValue <= 896){
    led = 11;
    brightness = map(sensorValue, 768, 896, 0, 255);
  }else if (sensorValue >= 896 && sensorValue <= 1024){
    led = 12;
    brightness = map(sensorValue, 896, 1024, 0, 255);
  }

  if (brightness >= 0 && brightness <= 255){
    analogWrite(led, brightness);
  }
//  analogWrite(10, 220);
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability
}`

