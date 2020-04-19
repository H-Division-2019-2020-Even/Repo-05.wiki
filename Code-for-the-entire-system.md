# Code
int IRSensor=2; // connect ir sensor to arduino pin 2
int LED=13; //connect led to arduino pin 13
void setup() {
  // put your setup code here, to run once:
pinMode(IRSensor,INPUT); // sensor pin INPUT
pinMode(LED,OUTPUT); // Led pin OUTPUT
}

void loop() {
  // put your main code here, to run repeatedly:
 int statusSensor=digitalRead (IRSensor);

 if(statusSensor==1)
    digitalWrite(LED,LOW); // LED LOW
 
 else
 
  digitalWrite(LED,HIGH); // LED High  
 
} 
int irsensor=13;
void setup() {
  // put your setup code here, to run once:
pinMode(11,OUTPUT);
pinMode(12,OUTPUT);
pinMode(irsensor,INPUT);
}



void loop() {
  // put your main code here, to run repeatedly:
  int status =digitalRead(irsensor);
  if(status==1)
  {
digitalWrite(11,HIGH);
digitalWrite(12,LOW);
delay(1000);    
  }
  if(status==0)
  {
digitalWrite(11,LOW);
digitalWrite(12,LOW);
delay(1000);    
  }
}  
void setup() {
  // put your setup code here, to run once:
Serial.begin(9600);
pinMode(12,OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
digitalWrite(12,HIGH);
delay(1000);
digitalWrite(12,LOW);
delay(1000);
}