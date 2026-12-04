
# Robot Control System

## 1. Overview

The SnakeBot control system was developed for a physical,
multi-joint articulated robotic platform with eight MG995
servo motors and two DC motors.

The control architecture uses a Raspberry Pi 4 for
actuator command generation, software-enforced joint-angle
constraints, servo initialization, and locomotion control.

My responsibilities focused on embedded control software,
electrical integration, actuator interfacing, and physical
hardware testing.

![Physical SnakeBot](../assets/robot_assembled.jpg)

## 2. Control Architecture

The system is divided into two actuator subsystems:

- Multi-joint servo actuation for body articulation.
- DC motor actuation for wheeled locomotion.

```mermaid
flowchart TD
    A[Robot Motion Commands] --> B[Raspberry Pi 4]
    B --> C[Joint Position Commands]
    C --> D[Joint Limit Enforcement]
    D --> E[PCA9685 PWM Controller]
    E --> F[Pitch Servo Motors]
    E --> G[Yaw Servo Motors]
    B --> H[Locomotion Commands]
    H --> I[L298N Motor Driver]
    I --> J[Front DC Motor]
    I --> K[Rear DC Motor]
```

The diagram represents the functional control architecture
based on the original project documentation.

## 3. Multi-Joint Robot Configuration

![Joint configuration](../assets/joint_configuration.png)

The intermediate robot links incorporate perpendicular
servo axes that enable pitch and yaw articulation.

- Pitch: Vertical articulation and link lifting.
- Yaw: Lateral articulation and directional maneuvering.

The eight servo-controlled joints provide eight commanded
rotational coordinates.

The joint-position vector can be represented as:

$$
\mathbf{q} =
\begin{bmatrix}
q_1 & q_2 & q_3 & q_4 &
q_5 & q_6 & q_7 & q_8
\end{bmatrix}^{T}
$$

Each element represents the angular position command
associated with an individual servo actuator.

The perpendicular actuator arrangement supports motion
across two rotational axes.

## 4. Joint-Space Position Commanding

The Raspberry Pi generates desired angular position
commands for individual servo motors.

These commands are transmitted to the PCA9685 PWM
controller through the I2C communication interface.

The actuator command pipeline consists of:

1. Generate a desired joint position.
2. Check the permitted angular range.
3. Restrict commands outside the permitted range.
4. Send the position command to the PWM controller.
5. Actuate the corresponding servo motor.

The software operates at the joint-position command
level rather than directly commanding actuator torque.

## 5. Software-Enforced Joint Limits

### Motivation

Although the MG995 servo motors have a nominal
180-degree angular range, the mechanical assembly
restricts the usable range of each joint.

The perpendicular arrangement of the servo motors
and neighboring mechanical links introduces physical
motion constraints.

Unrestricted angular commands can potentially cause:

- Mechanical interference between links.
- Excessive actuator loading.
- Commands outside the permitted range of motion.
- Unintended body configurations.

To address this, angular constraints were implemented
in the control software.

### Mathematical Representation

For each joint, the permitted position satisfies:

$$
q_{\min,i} \leq q_i \leq q_{\max,i}
$$

where:

- $q_i$ represents the joint position.
- $q_{\min,i}$ represents the minimum permitted angle.
- $q_{\max,i}$ represents the maximum permitted angle.

A standard method of enforcing such constraints
is position-command saturation:

$$
q_{\text{cmd},i} =
\min\left(
\max(q_{\text{desired},i},q_{\min,i}),
q_{\max,i}
\right)
$$

This restricts the requested position to the
allowable angular range.

### Representative Software Implementation

The following example illustrates a possible
implementation of the joint-limit concept.

It is explanatory code, not the recovered original
project source code.

```python
def enforce_joint_limits(
    target_angle,
    min_angle,
    max_angle
):
    if min_angle > max_angle:
        raise ValueError("Invalid joint limits")

    return max(
        min_angle,
        min(target_angle, max_angle)
    )
```

For example, if a joint has a permitted angular
range of 45 to 135 degrees:

| Requested Angle | Commanded Angle |
|---:|---:|
| 20 degrees | 45 degrees |
| 60 degrees | 60 degrees |
| 90 degrees | 90 degrees |
| 120 degrees | 120 degrees |
| 160 degrees | 135 degrees |

These numerical values are illustrative.
The original per-joint angular limits are not
currently available.

### Control Flow

```mermaid
flowchart TD
    A[Requested Joint Angle] --> B{Within Joint Limits?}
    B -->|Yes| C[Use Requested Angle]
    B -->|No| D[Restrict Angle to Permitted Range]
    C --> E[Send Position Command]
    D --> E
    E --> F[PCA9685 PWM Output]
    F --> G[Servo Actuation]
```

The software-enforced limits provide a basic
command-level protection mechanism.

They do not replace collision detection,
torque limiting, or independent hardware
safety mechanisms.

## 6. PWM-Based Servo Actuation

The PCA9685 provides multiple PWM output channels
for controlling the servo actuators.

The Raspberry Pi communicates with the PCA9685
through I2C.

The controller generates pulse signals corresponding
to the desired servo positions.

The conceptual relationship is:

$$
p(\theta) =
p_{\min} +
\frac{\theta-\theta_{\min}}
{\theta_{\max}-\theta_{\min}}
(p_{\max}-p_{\min})
$$

where:

- $\theta$ represents the desired servo angle.
- $p(\theta)$ represents the corresponding pulse width.
- $p_{\min}$ and $p_{\max}$ represent calibrated
  pulse-width boundaries.

This equation illustrates a common linear
angle-to-pulse-width mapping.

The original PWM frequency and pulse-width
calibration values are not currently available.

## 7. Servo Homing and Initialization

During physical integration, the servo motors were
initialized to a 90-degree home position.

The mechanical joints were attached relative to
this reference configuration.

The initialization process included:

1. Connecting the servo actuators.
2. Commanding the 90-degree reference position.
3. Attaching the mechanical links.
4. Testing individual joint movement.
5. Verifying the available range of motion.
6. Testing simultaneous actuator operation.

The 90-degree position served as an initialization
reference rather than a sensor-based homing procedure.

## 8. Multi-Axis Articulation

![Robot CAD configuration](../assets/robot_cad.png)

The perpendicular servo arrangement enables
pitch and yaw movement between neighboring links.

The design objectives included:

- Lateral body articulation.
- Vertical link lifting.
- Serpentine body configurations.
- Directional maneuvering through coordinated
  joint movements.

Individual joint commands must respect the
mechanical constraints of the assembled robot.

The original coordinated motion sequences and
gait-generation source code are currently unavailable.

No optimized or dynamically validated locomotion
gait is claimed.

## 9. DC Motor Control

The robot incorporates two DC motors for
forward and backward wheeled locomotion.

The motors are interfaced with the Raspberry Pi
through an L298N motor driver.

GPIO-based motor commands support:

- Forward movement.
- Backward movement.
- Motor direction selection.
- Motor speed adjustment.

A conceptual representation of PWM-based
speed commanding is the duty cycle:

$$
D = \frac{t_{\text{on}}}{T} \times 100\%
$$

where:

- $t_{\text{on}}$ is the signal on-time.
- $T$ is the PWM signal period.
- $D$ is the duty cycle.

Duty-cycle adjustment is a common method
of controlling average motor drive voltage.

Actual motor speed also depends on load,
supply voltage, friction, and motor characteristics.

No external closed-loop velocity controller
is claimed.

## 10. Electrical Integration

![Electrical architecture](../assets/circuit_diagram.png)

The control system integrates:

- Raspberry Pi 4.
- PCA9685 PWM controller.
- Eight MG995 servo motors.
- L298N motor driver.
- Two DC motors.
- I2C communication.
- GPIO interfaces.
- Actuator power and ground connections.

Electrical integration and actuator behavior
were evaluated on the physical robot.

## 11. Physical Hardware Validation

![Actuator testing](../assets/actuator_testing.jpg)

Hardware testing activities included:

| Test | Purpose |
|---|---|
| Servo initialization | Establish reference positions |
| Individual servo testing | Verify actuator response |
| Joint range-of-motion testing | Identify permitted movement |
| Joint-angle constraints | Restrict infeasible position commands |
| Multi-servo operation | Evaluate simultaneous actuation |
| Current-draw checks | Assess electrical loading |
| DC motor testing | Evaluate rotational behavior |
| Speed and direction adjustment | Verify locomotion commands |
| System integration | Integrate software and physical hardware |

The tests were conducted as part of the original
graduate robotics project.

Original quantitative measurement logs are not
currently available.

## 12. Control Scope and Limitations

The implemented control software focused on:

- Joint-space position commanding.
- Software-enforced angular constraints.
- Embedded actuator interfacing.
- Servo initialization.
- DC motor operation.
- Physical hardware integration and testing.

The servo actuators contain internal position
regulation mechanisms.

A custom low-level servo feedback controller
was not part of my documented implementation.

The following were not implemented or validated
as part of my documented contributions:

- Torque-level control.
- Impedance control.
- Custom PID controller tuning.
- Model predictive control.
- Whole-body dynamic control.
- External joint-state feedback control.
- Hard real-time control-loop guarantees.
- Formal stability analysis.

## 13. Potential Future Improvements

Future extensions of this platform could include:

### Motion Control

- Joint trajectory interpolation.
- Velocity and acceleration constraints.
- Coordinated serpentine gait generation.
- Smooth transitions between joint configurations.

### Feedback Control

- External joint position sensing.
- Closed-loop motor velocity control.
- Controller tuning and tracking-error evaluation.
- Actuator current monitoring.

### Robot Modeling and Simulation

- Forward and inverse kinematic modeling.
- Dynamic modeling of articulated links.
- URDF representation.
- MuJoCo or ROS 2 simulation.
- Simulation-based controller validation.

### System Reliability

- Motor fault detection.
- Communication timeout handling.
- Emergency stop functionality.
- Independent actuator safety mechanisms.

These are proposed extensions and are not
represented as completed work.

## 14. My Contributions

My responsibilities included the software and
electrical subsystems of the physical robot:

- Embedded actuator command software.
- Joint-angle constraint implementation.
- Servo position commanding.
- Servo initialization.
- PWM controller integration.
- I2C and GPIO communication.
- DC motor driver integration.
- Electrical integration.
- Physical actuator testing.

Mechanical CAD design and fabrication were
handled by other members of the project team.

## 15. Documentation Status

This document is based on the original project
presentation, available photographs, hardware
architecture, and recollection of the implemented
software.

The original source code is currently unavailable.

Mathematical representations, illustrative code,
and conceptual diagrams explain the engineering
principles underlying the system. They are not
claimed to be recovered original implementations.
