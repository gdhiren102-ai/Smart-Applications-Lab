## Aim

To implement NO/NC contacts, AND/OR logic, latch control and a simple motor permissive rung in OpenPLC Ladder Logic.

## Materials Required

- PC with OpenPLC
- OpenPLC Editor/Runtime
- Optional digital I/O trainer or simulator

## Procedure

1. Create variables START, STOP, PERMISSIVE and MOTOR.
2. Build the following self-hold logic.
3. Compile and run the project.
4. Test start, stop and permissive behavior.
5. Add an interlock that prevents MOTOR when PERMISSIVE is false.

## Output

![Experiment 08 simulation output](./EXP%208.png)

## Result

A basic OpenPLC ladder control with start/stop and permissive logic is implemented and tested.
