Good evening, everyone! First of all, I'm close to clueless on this. I've been working with the code all day to no avail.

I got the BME280 Sensor working to read the information (temperature, pressure, etc.) but as the prompt entails, I'm looking for ways to make my work more interactive.

I've been messing with the code trying to make a hybrid between the pushbutton and the BME280 code, in the sense that the sensor is the input and the LED is the output.

For example, this is the "excerpt" I'm getting from the pushbutton code:

```cpp
// constants won't change. They're used here to set pin numbers:
**const int buttonPin = 8;     // the number of the pushbutton pin**
const int ledPin =  4;      // the number of the LED pin

// variables will change:
**int buttonState = 0;         // variable for reading the pushbutton status**

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
 ** // initialize the pushbutton pin as an input:**
  **pinMode(buttonPin, INPUT);**
}
```

I'm trying to substitute the button's input for the Temperature readings as a variable, so this is how I'm trying to do that:

`int sensorState = bme.readTemperature();`

Using an IF statement from the pushbutton code as a starting point, I tried rewriting it to fit the sensor readings, like this:

```cpp
void loop() { 
    printValues();
    delay(delayTime);

      // read the state of the sensor value:
  **sensorState = digitalRead();**

  // checks the temperature. If it is, the temperature is HIGH:
  **if (bme.readTemperature() > 27 == HIGH)** {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
    // turn LED off:
    //digitalWrite(ledPin, LOW);
  }
}
```

My goal is, if the temperature rises above 27 degrees Celsius, the LED would light up. But I feel like I've messed around with the code a little too much, to the point where it isn't printing the info anymore. The code is apparently verified of any errors, however, so I was able to upload it to the Arduino and everything. So if anyone has any suggestions as to how I can get this LED to respond to the sensor, it would be greatly appreciated.

You can find the entirety of my code below:

```cpp
#include <Wire.h>
#include <SPI.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BME280.h>

#define BME_SCK 13
#define BME_MISO 12
#define BME_MOSI 11
#define BME_CS 10

#define SEALEVELPRESSURE_HPA (1013.25)

Adafruit_BME280 bme; // I2C
//Adafruit_BME280 bme(BME_CS); // hardware SPI
//Adafruit_BME280 bme(BME_CS, BME_MOSI, BME_MISO, BME_SCK); // software SPI

unsigned long delayTime;

const int ledPin = 2;
int sensorState = bme.readTemperature();

void setup() {

  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the sensor as an input:
  //pinMode(________, INPUT);
  
    Serial.begin(9600);
    Serial.println(F("BME280 test"));

    bool status;
    
    // default settings
    // (you can also pass in a Wire library object like &Wire2)
    status = bme.begin();  
    if (!status) {
        Serial.println("Could not find a valid BME280 sensor, check wiring!");
        while (1);
    }
    
    Serial.println("-- Default Test --");
    delayTime = 1000;

    Serial.println();
}


void loop() { 
    printValues();
    delay(delayTime);

      // read the state of the sensor value:
  //sensorState = digitalRead();

  // checks the temperature. If it is, the temperature is HIGH:
  if (bme.readTemperature() > 27 == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
    // turn LED off:
    //digitalWrite(ledPin, LOW);
  }
}

void printValues() {
    Serial.print("Temp in Celsius = ");
    Serial.print(bme.readTemperature());
    Serial.println(" *C");

    Serial.print("Temp in Fahrenheit = ");
    Serial.print((bme.readTemperature()*1.8)+32);
    Serial.print("F");
    Serial.println();

    Serial.print("Pressure = ");

    Serial.print(bme.readPressure() / 100.0F);
    Serial.println(" hPa");

    Serial.print("Approx. Altitude = ");
    Serial.print(bme.readAltitude(SEALEVELPRESSURE_HPA));
    Serial.println(" m");

    Serial.print("Humidity = ");
    Serial.print(bme.readHumidity());
    Serial.println(" %");

    Serial.println();
}
```

In terms of the midterm project, I'm still gathering materials; so I honestly haven't been able to touch it yet. But a lot of the things I've ordered online, like EL wire, should be coming in by the end of the day today so I can play around with it a little and get a feel for it. Will keep y'all posted with any further updates!