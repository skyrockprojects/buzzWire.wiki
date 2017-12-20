Welcome to the buzzWire wiki!

1. button with internal pullup
![](https://www.arduino.cc/en/uploads/Tutorial/inputPullupButton.png)

`arduino
#define ledPin 13
// constants won't change. They're used here to set pin numbers:
const int buttonPin = 12;     // the number of the pushbutton pin
int buttonState = 0;         // variable for reading the pushbutton status
void setup() {
  // put your setup code here, to run once:
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);      // Push-Button On Bread Board
}
void loop() {
  bool buttonState = digitalRead(12);  // store current state of pin 12
  digitalWrite(ledPin, buttonState);
  
}
`