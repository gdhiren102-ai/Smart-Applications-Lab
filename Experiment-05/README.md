## Aim

To measure distance using an HC-SR04 and use a threshold for object detection.

## Materials Required

- Arduino Uno or ESP32
- HC-SR04
- LED/buzzer
- Optional servo barrier

## Procedure

1. Connect the sensor.
2. Generate a 10 microsecond trigger pulse.
3. Use pulse In() to measure ECHO.
4. Calculate distance.
5. Set an object threshold such as 20 cm.
6. Move an object toward and away from the sensor and record the response.

## Output

![Experiment 05 simulation output](./Experiment-05-Wokwi.jpg)

## Result

Distance is measured and the object threshold is used to generate an output signal.
