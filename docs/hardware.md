
# Hardware and Electrical Architecture

## System Specifications

SnakeBot is a snake-inspired articulated robotic platform
developed using servo-driven body articulation and
DC motor-driven wheeled locomotion.

| Component | Specification | Quantity |
|---|---|---:|
| Main controller | Raspberry Pi 4 | 1 |
| Servo actuator | MG995 metal-gear servo | 8 |
| Servo controller | PCA9685 PWM controller | 1 |
| DC motor driver | L298N | 1 |
| DC motors | Wheeled locomotion | 2 |
| Mechanical structure | 3D-printed PLA links | Multiple |

## Electrical Architecture

![Circuit diagram](../assets/circuit_diagram.png)

```mermaid
flowchart LR
    A[Raspberry Pi 4] -->|I2C| B[PCA9685]
    A -->|GPIO| C[L298N]
    B -->|PWM| D[8 Servo Motors]
    C --> E[2 DC Motors]
```

The Raspberry Pi interfaces with two separate
actuator subsystems:

- PCA9685 for servo position commands.
- L298N for DC motor operation.

## Communication Interfaces

| Interface | Connected Components | Function |
|---|---|---|
| I2C | Raspberry Pi and PCA9685 | Servo controller communication |
| PWM | PCA9685 and MG995 | Servo position signals |
| GPIO | Raspberry Pi and L298N | DC motor control |

The servo motors use three-wire connections
consisting of power, ground, and signal.

The DC motors are connected to the L298N motor
driver, which receives control signals from
the Raspberry Pi.

## Mechanical Configuration

![Robot CAD](../assets/robot_cad.png)

The robot consists of articulated links arranged
around perpendicular rotational axes.

The intermediate links incorporate pitch and
yaw servo axes, while the first and last links
contain the DC motor assemblies.

![Joint configuration](../assets/joint_configuration.png)

The perpendicular servo arrangement enables
lateral and vertical articulation.

The mechanical geometry determines the permitted
range of motion of the individual joints.

## Physical Structure

![3D printed links](../assets/3d_printed_links.png)

The structural components were fabricated using
3D-printed PLA.

The first link houses the Raspberry Pi, actuator
drivers, and battery assembly.

Mechanical design and fabrication were completed
by other members of the project team.

## Documentation Limitations

The original circuit diagram is retained as project
documentation. Exact pin assignments and electrical
calibration parameters are currently unavailable.

## Related Documentation

- [Control System](control_system.md)
- [Physical Hardware Testing](testing.md)
