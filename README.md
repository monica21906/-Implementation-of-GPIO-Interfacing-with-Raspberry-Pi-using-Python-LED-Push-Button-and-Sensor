# Experiment: Implementation of GPIO Interfacing with Raspberry Pi using Python – LED, Push Button, and Sensor
# 1. AIM
To implement and simulate GPIO interfacing with Raspberry Pi using Python by controlling an LED, reading the input from a push button, and interfacing a sensor using the Wokwi online simulator.

# 2. APPARATUS REQUIRED
<img width="432" height="405" alt="image" src="https://github.com/user-attachments/assets/e61697fe-808e-44fe-8f2a-c5a82a1864cf" />

# Software Required

1. Wokwi Online Simulator
2. Python 3
3. Raspberry Pi GPIO Python library

# 3. THEORY
GPIO stands for General Purpose Input/Output. Raspberry Pi GPIO pins can be programmed as either input or output.

Output: Used to control devices such as LEDs.
Input: Used to read devices such as push buttons and sensors.
A Python program is used to configure and control the GPIO pins.
In this experiment:

The LED is connected to a GPIO output pin.
The push button is connected to a GPIO input pin.
The sensor is connected to another GPIO input pin.
Python is used to read the input and control the LED accordingly.
4. GPIO PIN CONNECTIONS
Component	Raspberry Pi GPIO	Function
LED Anode	GPIO 17	Output
LED Cathode	GND through 220 Ω	Ground
Push Button	GPIO 27	Input
Push Button other terminal	GND	Ground
Sensor VCC	5V/3.3V as required	Power
Sensor GND	GND	Ground
Sensor OUT	GPIO 22	Input
Note: The exact sensor connections depend on the sensor model used in your Wokwi circuit.

# 5. BLOCK DIAGRAM
```
              ┌──────────────────────┐
              │     Raspberry Pi     │
              │                      │
              │   GPIO 17 ───────────┼────> LED
              │                      │
              │   GPIO 27 <──────────┼──── Push Button
              │                      │
              │   GPIO 22 <──────────┼──── Sensor
              │                      │
              └──────────────────────┘
                         │
                         ▼
                       GND
```


<img width="1200" height="630" alt="image" src="https://github.com/user-attachments/assets/5834da7b-7de7-475c-9c53-0204f872d0b9" />

# 6. ALGORITHM
Start the program.
Import the required GPIO and time libraries.
Set the GPIO numbering mode.
Configure the LED pin as an output.
Configure the push button pin as an input.
Configure the sensor pin as an input.
Continuously read the push button and sensor.
If the required input condition is detected, turn ON the LED.
Otherwise, turn OFF the LED.
Repeat the process continuously.
Stop the program and clean up the GPIO pins.

# 7. PYTHON PROGRAM
```
import RPi.GPIO as GPIO
import time

# GPIO pin numbers
LED = 17
BUTTON = 27
SENSOR = 22

# GPIO setup
GPIO.setmode(GPIO.BCM)

GPIO.setup(LED, GPIO.OUT)
GPIO.setup(BUTTON, GPIO.IN, pull_up_down=GPIO.PUD_UP)
GPIO.setup(SENSOR, GPIO.IN)

try:
    while True:

        button_state = GPIO.input(BUTTON)
        sensor_state = GPIO.input(SENSOR)

        # Turn ON LED when button is pressed
        # or sensor detects an input
        if button_state == GPIO.LOW or sensor_state == GPIO.HIGH:
            GPIO.output(LED, GPIO.HIGH)
            print("LED ON")
        else:
            GPIO.output(LED, GPIO.LOW)
            print("LED OFF")

        time.sleep(0.2)

except KeyboardInterrupt:
    print("Program stopped")

finally:
    GPIO.cleanup()
```
Important
If your Wokwi sensor is a specific sensor such as PIR, ultrasonic, LDR, DHT11, etc., the Python code and connections should be changed accordingly. So I would prefer to see your PDF before you submit this.

# 8. PROCEDURE
Open the Wokwi simulator.
Create a Raspberry Pi-based project.
Add the required LED, resistor, push button, sensor and connecting wires.
Connect the LED to GPIO 17 through a 220 Ω resistor.
Connect the push button to GPIO 27.
Connect the sensor output to GPIO 22.
Connect the required VCC and GND connections.
Enter the Python program.
Run the simulation.
Press the push button and observe the LED.
Activate the sensor and observe the LED response.
Verify that the LED turns ON when the programmed input condition occurs.

# 9. EXPECTED OUTPUT
LED OFF
LED OFF
LED ON
LED ON
LED OFF
When the push button is pressed or the sensor detects the required condition, the LED glows.

When neither input condition is active, the LED remains OFF.

# 10. RESULT
The GPIO interfacing of LED, push button, and sensor with Raspberry Pi using Python was successfully implemented and simulated using the Wokwi simulator.
