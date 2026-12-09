## Aim

To acquire the analog output of an MQ-series gas sensor and create a threshold-based alarm.

## Materials Required

- Arduino Uno/ESP32
- MQ-2 or MQ-135 module
- LED
- Buzzer

## Procedure

1. Power the module and allow its required warm-up.
2. Read the analog value repeatedly.
3. Select a threshold from observed baseline data; do not assume a universal PPM calibration.
4. Trigger LED/buzzer when the measured value exceeds the threshold.
5. Record clean-air baseline and test values.

## Output

![Experiment 06 simulation output](./Experiment-06-Wokwi.jpg)

## Result

The sensor analog signal is acquired and a threshold alarm is implemented.
