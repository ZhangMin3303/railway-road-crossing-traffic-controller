# Public Project Report

## Project Title

Railway-Road Crossing Traffic Controller

铁路和公路交叉路口的交通控制器

## Background

The project simulates a railway-road crossing where trains can pass through a section between two pressure sensors. When any part of the train is inside the sensor interval, the road crossing should be blocked. After the train leaves the interval, road traffic can resume.

## Design Goal

Design and build a traffic controller that can:

- Detect train entry and exit using two sensor inputs.
- Control red and green road traffic lights.
- Represent barrier lowering and raising states.
- Trigger a buzzer when the crossing state changes.
- Display a 15-second countdown using seven-segment displays.

## Main Components

| Component | Role |
|---|---|
| 74LS04 | Signal inversion |
| 74LS32 | OR logic |
| 74LS74 | State holding with D flip-flops |
| 74LS192 | Countdown counter |
| TLC555 | Timing and pulse generation |
| 4511 | Seven-segment display decoding |
| LEDs | Red/green signal display |
| Buzzer | Audible warning |
| Seven-segment display | Countdown display |
| Breadboard and resistors/capacitors | Physical prototype implementation |

## Working Principle

Two momentary switches were used in the prototype to represent pressure sensors at two positions near the railway crossing.

When the first sensor is triggered, the circuit enters the train-passing state:

- Red LEDs turn on.
- Green LEDs turn off.
- Barriers are represented as lowered.
- The buzzer is triggered.
- The countdown circuit starts from 15 seconds.

When the second sensor is triggered, the circuit returns to the open-crossing state:

- Green LEDs turn on.
- Red LEDs turn off.
- Barriers are represented as raised.
- The buzzer is triggered again.
- The countdown circuit starts from 15 seconds.

When no train is inside the crossing section, the green light remains on and the barrier stays open.

## Simulation

The circuit was first designed and checked in Multisim. The simulation verified the logic behavior before physical breadboard construction.

Simulation screenshot:

```text
media/simulation_circuit_screenshot.png
```

Multisim source:

```text
schematics/traffic_controller_multisim.ms14
```

## Hardware Implementation

After simulation, the design was implemented on a breadboard. Components were placed according to the schematic, then wired and tested step by step.

During debugging, the first power-on test showed that the LEDs and buzzer did not respond correctly and the countdown did not start. A multimeter was used to check continuity and locate the problem. The issue was traced to a short circuit around the switch section. After replacing the problematic switch connection with direct wiring for testing, the circuit behavior matched the expected logic.

## Skills Demonstrated

- Requirement analysis for a control system.
- Digital logic circuit design.
- Sequential state control with flip-flops.
- Countdown logic with counters and seven-segment decoding.
- 555 timer application.
- Multisim circuit simulation.
- Breadboard assembly and debugging.
- Practical fault diagnosis with a multimeter.
- Engineering documentation and demonstration.

## Public Version Notice

This public report removes student ID, class information, collaborator names, and original grading/report metadata. The original course materials are kept locally and are not published in this repository.

