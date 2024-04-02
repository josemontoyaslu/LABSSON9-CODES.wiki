Welcome to the LABSSON9-CODES wiki!

# Class Activity: Wiring Instructions and Arduino Code Instructions for Running the Ultrasonic Sensor
```
int trigpin = 8;       //into ENA pin9
int echopin = 7;
int dt = 500;

void setup() {
  // Set all the motor control pins to outputs
  pinMode(trigpin, OUTPUT);
  pinMode(echopin, INPUT);
  Serial.begin(9600);
}

void loop(){
  digitalWrite(trigpin, LOW);
  delayMicroseconds(10);
  digitalWrite(trigpin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigpin, LOW);
  delayMicroseconds(10);


  int duration = pulseIn(echopin,HIGH);   //in microseconds
  int distance = duration/(29.1*2);
  Serial.print("duration: ");
  delay(dt);
  Serial.println(duration);
  delay(dt);
  Serial.println(distance);
  delay(dt);


  unsigned long currentTime = micros();
  Serial.print(currentTime);
  Serial.print(","); 
  Serial.print(distance);


  // Add a delay before the next measurement
  delay(10); 
  }
```

## ****Visualizing Sensor Data****
```
import serial
import time


# Configuration
serial_port = 'COM11'  # Change this to your Arduino's serial port
baud_rate = 9600  # Change this to the baud rate of your Arduino
output_file_path = 'sensor_data.csv'


# Opening the serial port and the output file
with serial.Serial(serial_port, baud_rate) as ser, open(output_file_path, 'w') as outfile:
    print(f"Reading from serial port {serial_port} and writing to {output_file_path}...")


    try:


        while True:
            # Read one line from the serial port
            line = ser.readline().decode('utf-8').strip()


            # Combine the timestamp and data
            csv_line = f"{line}\n"
            
            # Write the line to the output file
            outfile.write(csv_line)


            # Optionally, print to console for monitoring
            print(csv_line, end='')


    except KeyboardInterrupt:
        # User interrupted the process, exit gracefully
        print("Data collection stopped by user.")

```

# Sensor Data Calibration And Applying it to the Ultrasonic Sensor Data
```
int trigpin = 8;       //into ENA pin9
int echopin = 7;
int dt = 200;

void setup() {
  // Set all the motor control pins to outputs
  pinMode(trigpin, OUTPUT);
  pinMode(echopin, INPUT);
  Serial.begin(9600);
}


void loop(){
  digitalWrite(trigpin, LOW);
  delayMicroseconds(10);
  digitalWrite(trigpin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigpin, LOW);
  delayMicroseconds(10);


  int duration = pulseIn(echopin,HIGH);   //in microseconds
  int distance = duration/(29.1*2);
  int fixeddistance = 1.05*distance+.129; 
  delay(dt);

  unsigned long currentTime = micros();
  Serial.print(currentTime);
  Serial.print(","); 
  Serial.println(distance);


  // Add a delay before the next measurement
  delay(10); 
  }
```

# Noise Removal for Sensors and Applying it to the Ultrasonic Sensor Data
````
int trigpin = 8;       //into ENA pin9
int echopin = 7;
int dt = 200;


const int windowSize = 5; // The number of readings to smooth. This is your "window size."
int distanceReadings[windowSize]; // Array to store recent distance readings.
int readIndex = 0; // Index of the current reading in the array.
long total = 0; // For calculating the sum of the window's readings.
float average = 0; // For storing the calculated average distance.


void setup() {
  // Set all the motor control pins to outputs
  pinMode(trigpin, OUTPUT);
  pinMode(echopin, INPUT);
  Serial.begin(9600);


  // Initialize all elements of the distanceReadings array to 0
for (int i = 0; i < windowSize; i++) {
    distanceReadings[i] = 0;
}
}


void loop(){
  digitalWrite(trigpin, LOW);
  delayMicroseconds(10);
  digitalWrite(trigpin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigpin, LOW);
  delayMicroseconds(10);


  int duration = pulseIn(echopin,HIGH);   //in microseconds
  int distance = duration/(29.1*2);
  int fixeddistance = 1.05*distance+.129; 
 /* Serial.print("duration: ");
  delay(dt);
  Serial.println(duration);
  delay(dt);
  Serial.println(distance);
  Serial.println(fixeddistance);*/
  delay(dt);


 float newDistance = 1.05*distance+.129;


    // Subtract the oldest reading from total before adding the new one
    total = total - distanceReadings[readIndex];
    // Store the new reading
    distanceReadings[readIndex] = newDistance;
    // Add the new reading to the total
    total = total + distanceReadings[readIndex];


    // Move to the next position in the array, wrapping around if necessary. 
    // Explaining this line of code: 
    // Assume windowSize is 5, meaning the array can hold 5 measurements. Here’s what happens as readIndex increments:
    // Initially, readIndex = 0.
    // After one loop, readIndex = (0 + 1) % 5 = 1.
    // This continues until readIndex = 4 (the last valid index for the array).
    // On the next increment, readIndex = (4 + 1) % 5 = 5 % 5 = 0. Thus, readIndex loops back to the start of the array.
    readIndex = (readIndex + 1) % windowSize;


    // Calculate the average
    average = (float)total / windowSize;
    
    // Print the moving average distance
    Serial.println(average);
    Serial.print(",");
    Serial.println(newDistance);
 


 /* unsigned long currentTime = micros();
  Serial.print(currentTime);
  Serial.print(","); 
  Serial.println(distance);*/


  // Add a delay before the next measurement
  delay(10); 
  }

```

