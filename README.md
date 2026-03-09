// Ebike Regenerative Braking Energy Monitor
// Measures recovered energy during braking

const int voltagePin = A0;
const int currentPin = A1;

float recoveredEnergy = 0;
unsigned long lastTime;

void setup() {
  Serial.begin(9600);
  lastTime = millis();
}

float readVoltage() {
  int val = analogRead(voltagePin);
  return (val * 5.0 / 1023.0) * 11.0; // voltage divider scaling
}

float readCurrent() {
  int val = analogRead(currentPin);
  return (val * 5.0 / 1023.0) * 10.0; // example current scaling
}

void loop() {

  float voltage = readVoltage();
  float current = readCurrent();

  unsigned long now = millis();
  float dt = (now - lastTime) / 3600000.0; // hours
  lastTime = now;

  // Energy recovered (Wh)
  float energy = voltage * current * dt;
  recoveredEnergy += energy;

  Serial.print("Voltage: ");
  Serial.print(voltage);

  Serial.print(" V  Current: ");
  Serial.print(current);

  Serial.print(" A  Recovered Energy: ");
  Serial.print(recoveredEnergy);
  Serial.println(" Wh");

  delay(800);
}
