# Turntable Controller (GRBL)

An Arduino sketch that drives a **motorised turntable** through a **GRBL** motion controller. A button cycles the motor through states — stop, clockwise, stop, anticlockwise — using an interrupt, sending GRBL g-code/commands over serial.

---

## What it does

- Communicates with **GRBL** over serial at **115200 baud** and unlocks motion with `$X`.
- Uses a **button interrupt** (falling edge) to advance a `motorState` machine: stop → clockwise → stop → anticlockwise.
- Issues the corresponding motor commands for each state.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Motion | GRBL controller (serial, 115200) |
| Input | Push button (interrupt-driven) |

## Project structure

```
code.ino   GRBL serial control + button-driven motor state machine
```

## Getting started

1. Flash GRBL to the motion controller and wire it to the Arduino's serial.
2. Wire the control button to the interrupt pin.
3. Upload and press the button to cycle rotation direction.

## Notes

- Assumes a GRBL-based stepper setup; adjust the commands for your axis/steps-per-unit configuration.

---

© MwarandusLab. All rights reserved.
