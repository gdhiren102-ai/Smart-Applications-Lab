## Aim

To install and explore OpenPLC, create a basic IEC 61131-3 project and verify digital input/output mapping.

## Materials Required

- PC/laptop
- OpenPLC Editor and Runtime
- Push button or digital input
- LED or digital output indicator
- Optional PLC trainer / simulator

## Procedure

1. Install OpenPLC Editor and Runtime appropriate to the lab PC/target.
2. Create a new project and select Ladder Logic.
3. Create variables for one digital input and one digital output.
4. Assign the input and output locations according to the selected target.
5. Create a rung: START_INPUT -> OUTPUT.
6. Compile/build the project and download/run it on the Runtime target.
7. Toggle the input and verify that the output follows it.
8. Stop the PLC, change the rung to include a NOT/NC condition, rebuild and repeat.

## Output

![Experiment 01 simulation output](./EXP%201.png)

## Result

The student successfully creates, maps and tests a basic OpenPLC program.
