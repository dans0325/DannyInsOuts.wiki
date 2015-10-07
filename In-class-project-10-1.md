Kenny and I made a fan that turned on with a button press.



/***************************************/
const int motorIn1 = 9;  //attach to one of the pin of the motor
const int motorIn2 = 10;  //attach to another pin of the motor
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPinW =  4;
int ledPinR = 7;
int buttonState = 0;
/***************************************/
void setup()
{
  pinMode(motorIn1,OUTPUT);  //initialize the motorIn1 pin as output 
  pinMode(motorIn2,OUTPUT);  //initialize the motorIn2 pin as output 
  // initialize the LED pin as an output:
  pinMode(ledPinW, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
  pinMode(ledPinR, OUTPUT);
  digitalWrite(ledPinR, HIGH);
}
/****************************************/
void loop(){
  buttonState = digitalRead(buttonPin);
if (buttonState == HIGH){
  digitalWrite(ledPinW, HIGH);
  counterclockwise(250);  //rotate counterclockwise
  //delay(100);  //wait for a second
  digitalWrite(ledPinR, LOW);
}
  if (buttonState == LOW){
    counterclockwise(0); 
  }
}
/****************************************/
//The function to drive motor rotate clockwise
void clockwise(int Speed)
{
  analogWrite(motorIn1,Speed);  //set the speed of motor
  analogWrite(motorIn2,0);  //stop the motorIn2 pin of motor
}
//The function to drive motor rotate counterclockwise
void counterclockwise(int Speed)
{
  analogWrite(motorIn1,200);  //stop the motorIn1 pin of motor
  analogWrite(motorIn2,Speed);  //set the speed of motor
}
/****************************************/