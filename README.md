
# SnakeBot — Multi-Joint Robot Control

![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%204-red)
![Robotics](https://img.shields.io/badge/Robotics-Physical%20Robot-blue)
![Control](https://img.shields.io/badge/Control-Joint%20Position-green)
![Communication](https://img.shields.io/badge/Interface-I2C%20%7C%20GPIO-orange)

A snake-inspired articulated physical robot developed
as part of the ME225 graduate robotics course at the
University of California, Riverside.

The platform combines multi-axis body articulation,
embedded actuator control, software-enforced joint
constraints, and wheeled locomotion.

## Physical Prototype

![SnakeBot prototype](assets/robot_assembled.jpg)


### Robot Demonstration Videos

- [Physical Robot Demonstration 1](demo/demo.mp4)
- [Physical Robot Demonstration 2](demo/demo2.mp4)

[Additional demonstration media](demo/)


## Project Highlights

- Eight MG995 servo actuators for body articulation.
- Two DC motors for wheeled locomotion.
- Perpendicular pitch and yaw joint configuration.
- Raspberry Pi-based embedded control.
- Software-enforced joint-angle constraints.
- Physical actuator and electrical system testing.

## My Contributions

I was responsible for the software and electrical
subsystems of the robot.

My contributions included:

- Implementing individual servo position commands
  and software-defined angular limits.
- Integrating the Raspberry Pi with the PCA9685
  PWM controller through I2C.
- Integrating DC motors through the L298N motor
  driver using GPIO.
- Implementing servo initialization and motor
  speed and direction commands.
- Participating in physical actuator testing,
  joint range-of-motion validation, and
  electrical integration.

Mechanical CAD design and fabrication were handled
by other members of the project team.

## System Architecture

```mermaid
flowchart TD
    A[Raspberry Pi 4]
    A --> B[Joint Position Commands]
    B --> C[Software Joint Limits]
    C -->|I2C| D[PCA9685]
    D --> E[8 MG995 Servos]
    A -->|GPIO| F[L298N]
    F --> G[2 DC Motors]
    E --> H[Body Articulation]
    G --> I[Wheeled Locomotion]
```

## Hardware

| Component | Function |
|---|---|
| Raspberry Pi 4 | Embedded control |
| MG995 Servo Motors | Pitch and yaw articulation |
| PCA9685 | PWM servo interfacing |
| L298N | DC motor control |
| DC Motors | Wheeled locomotion |
| 3D-Printed PLA Links | Mechanical structure |

## Joint-Level Control

![Joint configuration](assets/joint_configuration.png)

The perpendicular servo arrangement enables
pitch and yaw motion between robot links.

Software-defined angular constraints restrict
the commanded joint positions to mechanically
permitted ranges:

$$
q_{\min,i}\leq q_{\mathrm{cmd},i}\leq q_{\max,i}
$$

The control software operates at the servo
position-command level rather than directly
controlling actuator torque.

## Hardware Validation

![Actuator testing](assets/actuator_testing.jpg)

Physical testing included:

- Servo initialization to a 90-degree reference position.
- Joint range-of-motion verification.
- Simultaneous servo operation and current-draw checks.
- DC motor speed and direction adjustments.

## Engineering Documentation

| Document | Description |
|---|---|
| [Hardware Architecture](docs/hardware.md) | Electrical system and component integration |
| [Control System](docs/control_system.md) | Joint constraints, position commands, and control principles |
| [Physical Testing](docs/testing.md) | Original hardware validation activities |
| [Demonstration](demo/) | Physical robot demonstration media |

## Technologies

Raspberry Pi, embedded robotics software, PWM,
I2C, GPIO, PCA9685, L298N, servo motor control,
DC motor control, and physical hardware integration.

## Project Status

The physical prototype was developed and tested
during the original graduate robotics course.

The original software source code and quantitative
test logs are currently unavailable.

This repository preserves the project architecture,
hardware documentation, physical testing evidence,
and engineering contributions.

Any illustrative code or mathematical formulations
are identified separately from the original
implementation.

## Project Team

- Prerana Pemmaraju
- Anirudh Gudi
- Harshini Murugadoss

University of California, Riverside

Department of Mechanical Engineering

ME225 — Dr. Sheng
