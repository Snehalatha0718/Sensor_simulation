# Sensor_simulation
int sensorPin = A0;
int ledPin = 13;

void setup()
{
 pinMode(ledPin, OUTPUT);
 Serial.begin(9600);
}

void loop()
{
 int value = analogRead(sensorPin);

 float voltage = value * 5.0 / 1023.0;

 float temperature = (voltage - 0.5) * 100;

 Serial.println(temperature);

 if(temperature > 30)
 {
   digitalWrite(ledPin,HIGH);
 }
 else
 {
   digitalWrite(ledPin,LOW);
 }

 delay(1000);
}
