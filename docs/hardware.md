
# Hardware and Electrical Architecture

## 1. System Overview

SnakeBot is a physical, snake-inspired articulated robot
developed as part of the ME225 graduate robotics course
at the University of California, Riverside.

The platform integrates eight servo motors for multi-axis
body articulation and two DC motors for wheeled locomotion.

My contributions focused on the electrical and software
subsystems, actuator integration, and hardware testing.

![Physical SnakeBot](../assets/robot_assembled.jpg)

## 2. Hardware Components

| Component | Quantity | Function |
|---|---:|---|
| Raspberry Pi 4 | 1 | Embedded control and command generation |
| MG995 Servo Motors | 8 | Pitch and yaw articulation |
| DC Motors | 2 | Wheeled locomotion |
| PCA9685 | 1 | Multi-channel PWM servo control |
| L298N | 1 | DC motor driver |
| 3D-Printed PLA Links | Multiple | Articulated mechanical structure |

## 3. System Architecture

```mermaid
flowchart TD
    A[Raspberry Pi 4]
    A -->|I2C| B[PCA9685 PWM Controller]
    A -->|GPIO| C[L298N Motor Driver]
    B --> D[8 MG995 Servo Motors]
    C --> E[2 DC Motors]
    D --> F[Pitch and Yaw Articulation]
    E --> G[Wheeled Locomotion]
```

## 4. Embedded Computing Platform

The Raspberry Pi 4 serves as the main computing
and actuator command platform.

Its responsibilities include:

- Generating servo position commands.
- Enforcing software-defined joint-angle constraints.
- Communicating with the PCA9685 through I2C.
- Controlling DC motor operation through GPIO.
- Supporting actuator initialization and testing.

## 5. Servo Motor Subsystem

Eight MG995 metal-gear servo motors provide body
articulation across perpendicular rotational axes.

### Joint Configuration

![Joint configuration](../assets/joint_configuration.png)

The intermediate links use two perpendicular servo
axes to enable:

- Yaw articulation for lateral body movement.
- Pitch articulation for vertical link movement.

Although the servos have a nominal angular range
of 180 degrees, the mechanical structure restricts
the usable range of individual joints.

Software-defined angular constraints were introduced
to keep commanded positions within permitted limits.

## 6. PCA9685 PWM Controller

The PCA9685 provides multiple PWM output channels
for servo motor control.

The controller communicates with the Raspberry Pi
through the I2C interface.

The electrical interface includes:

- SDA — Serial data.
- SCL — Serial clock.
- Power and ground connections.
- Individual PWM signal channels.

Each servo is connected through power, ground,
and control signal connections.

## 7. DC Motor Subsystem

Two DC motors provide forward and backward
locomotion through the robot's wheel assemblies.

The L298N motor driver interfaces the DC motors
with the Raspberry Pi.

GPIO-based control supports:

- Motor direction control.
- Speed adjustment.
- Forward and backward movement.

## 8. Electrical Circuit Architecture

![Electrical circuit diagram](../assets/circuit_diagram.png)

The electrical system integrates the Raspberry Pi,
PCA9685, L298N, servo actuators, DC motors, and
their associated power connections.

Actuator current draw and simultaneous motor
operation were considered during physical testing.

## 9. Mechanical Integration

![Robot CAD model](../assets/robot_cad.png)

The mechanical structure consists of articulated
3D-printed PLA links.

The perpendicular arrangement of the servo motors
enables multi-axis movement between links.

![3D-printed links](../assets/3d_printed_links.png)

Mechanical CAD design and fabrication were handled
by other members of the project team.

My responsibilities focused on software, electrical
integration, actuator interfacing, and testing.

## 10. Physical Hardware Integration

![Actuator testing](../assets/actuator_testing.jpg)

Hardware integration included:

- Servo motor connections.
- PWM controller configuration.
- I2C communication.
- GPIO-based motor driver integration.
- Servo initialization.
- Joint range-of-motion validation.
- Motor speed and direction testing.

## 11. Documentation Limitations

This documentation is based on the original
graduate project materials and physical prototype.

The original source code, exact pin assignments,
per-joint angular limits, and numerical electrical
test measurements are currently unavailable.

The circuit diagram documents the project
architecture and is not a newly validated wiring guide.
