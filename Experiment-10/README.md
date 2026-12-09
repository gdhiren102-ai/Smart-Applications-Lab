## Aim

To implement a simple, safe handshake between a PLC-style controller and a microcontroller using digital I/O, with an optional serial link extension.

## Materials Required

- OpenPLC PC/soft PLC or physical PLC trainer
- Arduino or ESP32
- LEDs
- Push buttons
- Optional opto-isolated I/O modules

## Procedure

1. Define the signal table before wiring.
2. Program the microcontroller to assert READY until it receives CMD.
3. When CMD is received, run a short simulated task and assert DONE.
4. Clear DONE when CMD is removed.
5. In OpenPLC, create the corresponding command and status logic.
6. Test the sequence with LEDs before connecting real machinery.

## Output

![Experiment 10 simulation output](./Experiment-10-Wokwi.jpg)

## Result

A defined PLC–microcontroller handshake sequence is demonstrated without directly exposing the student breadboard to unsafe industrial voltages.
