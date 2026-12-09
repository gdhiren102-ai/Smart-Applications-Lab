## Aim

To use PLC timers and counters for delayed actuation and production counting.

## Materials Required

- PC with OpenPLC Editor/Runtime.
- Push button/digital simulator inputs.
- Optional lamps or simulator outputs.

## Procedure

1. Create TON T1 with PT = T#5s.
2. Use T1.Q to control a lamp/output.
3. Create CTU C1 with PV = 10.
4. Pulse SENSOR ten times and observe Q.
5. Use RESET to clear the counter.

## Output

![Experiment 09 simulation output](./EXP%209.png)

## Result

Timer and counter functions are implemented and verified through simulated input events.
