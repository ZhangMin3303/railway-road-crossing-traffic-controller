# Railway-Road Crossing Traffic Controller

> Public, privacy-safe version of an electronic technology course design project.

## Overview

This project implements a traffic controller for a railway-road crossing. The controller detects whether a train is between two pressure sensors and controls road signals, crossing barriers, a buzzer, and a 15-second countdown display.

本项目是一个铁路与公路交叉路口交通控制器的电子技术课程设计。系统通过两个压敏传感器信号判断火车是否位于交叉区间，并控制红绿灯、栏杆状态、蜂鸣器和 15 秒倒计时显示。

## What It Demonstrates

- Digital logic circuit design with combinational and sequential logic.
- Practical IC-level system integration using logic gates, flip-flops, counters, timers, and display drivers.
- Multisim schematic design and simulation.
- Breadboard prototyping and hardware debugging.
- Translating a requirement specification into a working physical circuit.
- Debugging physical circuit issues with a multimeter and iterative wiring checks.

## Functional Requirements

- When a train enters the crossing section, the barriers are lowered.
- Red traffic lights turn on while the crossing is blocked.
- Green traffic lights turn on when the crossing is open.
- A buzzer sounds for 15 seconds when the barriers change state.
- A seven-segment display shows the 15-second countdown.

## Technical Stack

| Area | Details |
|---|---|
| Simulation | Multisim |
| Prototyping | Breadboard hardware implementation |
| Logic design | Combinational logic, sequential logic, state holding |
| ICs and modules | 74LS04, 74LS32, 74LS74, 74LS192, TLC555, CD4511/4511, LEDs, buzzer, seven-segment display |
| Debugging | Multimeter continuity and short-circuit checks |

## Repository Structure

```text
docs/
  project_report_public.md
  contribution_note_public.md
  privacy_redaction_notes.md
schematics/
  traffic_controller_multisim.ms14
media/
  simulation_circuit_screenshot.png
  README.md
```

## My Role

This was a course design project. In the public version, personal identifiers and collaborator information have been removed.

My main work included:

- Leading the project organization and design implementation.
- Independently completing the Multisim simulation schematic.
- Leading the physical breadboard implementation and debugging.
- Creating and explaining the demonstration videos.
- Participating in material selection, purchasing, report writing, and final analysis.

## Privacy Note

The original course report, contribution note, compressed archive, and videos may contain personal information such as student ID, class information, collaborator names, voice, or local environment details. They are intentionally not included in this public repository.

公开仓库不包含原始报告、原始压缩包和原始视频，以避免泄露学号、班级、同伴姓名、声音或拍摄环境等个人信息。

## How to Open the Circuit

Open the Multisim source file:

```text
schematics/traffic_controller_multisim.ms14
```

The file requires NI Multisim or a compatible version that can open `.ms14` files.

## Project Value for Portfolio

This project shows hardware-oriented engineering ability: requirement analysis, circuit design, EDA simulation, component-level implementation, physical debugging, and final demonstration. It complements software and AI projects by showing that the designer can build and debug real systems, not only write code.

