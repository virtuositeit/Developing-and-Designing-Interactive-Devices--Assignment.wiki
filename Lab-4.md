# Lab 4

Eric Jui-Chun Chien  
Net ID: jc3256

## Part A. Revisiting Blink

### 1.Blinking LEDs with Arduino

**a.What line(s) of code do you need to change to make the LED blink (like, at all)?**  
pinMode(9, OUTPUT);
digitalWrite(9, HIGH);   
digitalWrite(9, LOW);  

**b. What line(s) of code do you need to change to change the rate of blinking?**  
delay(1000); 1000 represents 1 second, it could be any number that is larger enough for humans to perceive the blinking as there would be residual image in human eyes. 

**c. What circuit element would you want to add to protect the board and external LED?**  
Resistor could protect the board and the external LED


### 2. Digitally toggle LEDs on and off using the Arduino

**a.Which lines do you need to modify to correspond with your button and LED pins?**  
change the ledPin to 9. 
const int ledPin =  9;

**b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.**  

// constants won't change. They're used here to set pin numbers:  
const int buttonPin = 2;     // the number of the button pin  
const int ledPin = 9;      // the number of the LED pin  

// variables will change:  
int buttonState = 0;         // variable for reading the pushbutton status  

void setup() {  
  // initialize the LED pin as an output:  
  pinMode(ledPin, OUTPUT);  
  // initialize the pushbutton pin as an input:  
  pinMode(buttonPin, INPUT);  
}  

void loop() {  
  // read the state of the pushbutton value:  
  buttonState = digitalRead(buttonPin);  

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:  
  if (buttonState == HIGH) {  
    // turn LED on:  
    digitalWrite(ledPin, HIGH);  
  } else {  
    // turn LED off:  
    digitalWrite(ledPin, LOW);  
  }  
}  


### 3. Fading LEDs on and off using Arduino

**a.Which line(s) of code do you need to modify to correspond with your LED pin?**
No need for modification. ledPin had already been set to 9 in the example code. 

**b.How would you change the rate of fading?**  
fadeValue could be changed to other values so that the LED fading rate will change accordingly.

## Part B. Advanced Inputs  

### Potentiometer  

**a. Post a copy of your new code in your lab write-up.**  
int sensorPin = A0;    // select the input pin for the potentiometer  
int ledPin = 9;      // select the pin for the LED  
int sensorValue = 0;  // variable to store the value coming from the sensor  

void setup() {  
  // declare the ledPin as an OUTPUT:  
  pinMode(ledPin, OUTPUT);  
}  

void loop() {  
  // read the value from the sensor:  
  sensorValue = analogRead(sensorPin);  
  // turn the ledPin on  
  digitalWrite(ledPin, HIGH);  
  // stop the program for <sensorValue> milliseconds:  
  delay(sensorValue);  
  // turn the ledPin off:  
  digitalWrite(ledPin, LOW);  
  // stop the program for for <sensorValue> milliseconds:  
  delay(sensorValue);  
}  

### 2. Force Sensitive Sensor

**a.What resistance values do you see from your force sensor**  
The values changes from 0-1023.  

**b. What kind of relationship does the resistance have as a function of the force applied? **  
Based on the given FSR data sheet, there should be a logarithmic relationship instead of linear.   

**c. Can you change the LED fading code values so that you get the full range of output voltages from the LED when using your FSR?**  
The value that was written to the LED should change to sensorValue/4 due to the value of LED range from 0 to 255. (digitalWrite(ledPin, sensorValue/4);)

## Part C. Writing to the LCD

**a.What voltage level do you need to power your display? **  
5v

**b. What voltage level do you need to power the display backlight?**  
3.3v

**b. What was one mistake you made when wiring up the display? How did you fix it?**  
I forgot to connect pin15 on the LCD to 3v output and the background is too dark to display the message. After I connected pin15 to the 3v pin on Metro Mini, the display backlight worked perfectly.

**c. What line of code do you need to change to make it flash your name instead of "Hello World”?**  
lcd.print(“Eric Chien”);

**d. Include a copy of your Lowly Multimeter code in your lab write-up.**  
// include the library code:  
#include <LiquidCrystal.h>  

int sensorPin = A0;    // select the input pin for the potentiometer  
int sensorValue = 0;  // variable to store the value coming from the sensor  
// initialize the library by associating any needed LCD interface pin  
// with the arduino pin number it is connected to  
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;  
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);  

void setup() {  
  // set up the LCD's number of columns and rows:  
  lcd.begin(16, 2);  
}  

void loop() {  
  // read the value from the sensor:  
  sensorValue = analogRead(sensorPin);  
  // set the cursor to column 0, line 1  
  // (note: line 1 is the second row, since counting begins with 0):  
  lcd.setCursor(0, 1);  
  // print the number of seconds since reset:  
  lcd.print(sensorValue);  
}  

**e. Include a copy of your FSR thumb wrestling code in your lab write-up.**
// include the library code:  
#include <LiquidCrystal.h>  

int sensorPin1 = A0;    // select the input pin for the potentiometer  
int sensorPin2 = A1;  
int sensorValue1 = 0;  // variable to store the value coming from the sensor  
int sensorValue2 = 0;   
// initialize the library by associating any needed LCD interface pin  
// with the arduino pin number it is connected to  
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;  
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);  

void setup() {  
  // set up the LCD's number of columns and rows:  
  lcd.begin(16, 2);  
}  

void loop() {  
  // read the value from the sensor:  
  sensorValue1 = analogRead(sensorPin1);  
  sensorValue2 = analogRead(sensorPin2);  
  // set the cursor to column 0, line 1  
  // (note: line 1 is the second row, since counting begins with 0):  
  lcd.setCursor(0, 1);  
  // print the number of seconds since reset:  
  if (sensorValue1 > sensorValue2) {  
    lcd.print(“First People wins!”);  
  } else {  
    lcd.print(“Second People wins!”);  
  }  
}  
