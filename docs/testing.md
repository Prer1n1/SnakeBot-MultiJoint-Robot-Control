
# Physical Robot Testing and Hardware Validation

## 1. Overview

Physical hardware testing was conducted during the
development of SnakeBot, a multi-joint articulated
robot developed at the University of California,
Riverside.

The testing process focused on actuator initialization,
electrical integration, joint range-of-motion validation,
motor operation, and physical system integration.

My responsibilities focused on the software and
electrical subsystems of the robot.

![Physical SnakeBot](../assets/robot_assembled.jpg)

## 2. Testing Objectives

The primary testing objectives were:

- Verify individual servo motor operation.
- Establish consistent servo reference positions.
- Validate mechanical joint ranges of motion.
- Restrict commands outside permitted angular ranges.
- Evaluate simultaneous actuator operation.
- Check electrical loading and current draw.
- Verify DC motor speed and direction.
- Integrate the electrical and software subsystems
  with the physical mechanical structure.

## 3. Hardware Testing Setup

![Actuator testing setup](../assets/actuator_testing.jpg)

The testing setup consisted of:

| Component | Purpose |
|---|---|
| Raspberry Pi 4 | Embedded command generation |
| PCA9685 | Multi-channel PWM servo interfacing |
| MG995 Servo Motors | Joint articulation |
| L298N | DC motor driver |
| DC Motors | Wheeled locomotion |
| Power Supply | Electrical power delivery |
| 3D-Printed Links | Mechanical integration |

The actuator subsystems were tested before and
during integration with the mechanical structure.

## 4. Hardware Bring-Up Process

```mermaid
flowchart TD
    A[Electrical Connections] --> B[Individual Motor Testing]
    B --> C[Servo Initialization]
    C --> D[Mechanical Integration]
    D --> E[Range-of-Motion Testing]
    E --> F[Joint Limit Enforcement]
    F --> G[Multi-Servo Testing]
    G --> H[DC Motor Testing]
    H --> I[Physical System Integration]
    I --> J[Robot Demonstration]
```

This diagram represents the general hardware
integration and testing workflow.

## 5. Servo Motor Testing

### 5.1 Individual Actuator Testing

The MG995 servo motors were connected to the
PCA9685 PWM controller.

Individual actuator operation was tested to
verify that position commands could be transmitted
from the Raspberry Pi through the I2C interface
and PWM controller.

Testing focused on:

- Electrical connectivity.
- Response to position commands.
- Servo movement.
- Actuator orientation.
- Integration with the mechanical joints.

### 5.2 Servo Initialization

All servo motors were commanded to a 90-degree
reference position before attaching the
mechanical links.

This established a consistent starting position
for mechanical integration.

The initialization procedure involved:

1. Connecting the servo actuators.
2. Commanding the 90-degree reference position.
3. Attaching the corresponding mechanical joints.
4. Testing movement relative to the reference position.

The procedure used commanded reference positions
rather than sensor-based homing.

### 5.3 Joint Range-of-Motion Testing

![Joint configuration](../assets/joint_configuration.png)

The robot contains perpendicular servo axes
for pitch and yaw articulation.

The mechanical assembly restricts the usable
angular range of each joint.

Range-of-motion testing was performed to
evaluate movement within the physical
constraints of the assembled links.

The testing process informed the implementation
of software-defined angular constraints.

The original numerical joint-angle limits
are currently unavailable.

## 6. Joint Limit Enforcement

Software-enforced angular constraints were
implemented to prevent position commands
outside the permitted joint range.

The general constraint is:

$$
q_{\min,i} \leq q_{\mathrm{cmd},i} \leq q_{\max,i}
$$

where:

- q_min represents the minimum permitted joint angle.
- q_max represents the maximum permitted joint angle.
- q_cmd represents the commanded joint position.

The purpose of joint-limit enforcement was to:

- Restrict mechanically infeasible commands.
- Reduce the risk of interference between links.
- Avoid commanding excessive joint movement.
- Support actuator and mechanical protection.

The following table illustrates representative
joint-limit validation cases.

| Test Case | Expected Behavior |
|---|---|
| Command within permitted range | Accept position command |
| Command below minimum angle | Prevent out-of-range command |
| Command above maximum angle | Prevent out-of-range command |
| Command at permitted boundary | Allow boundary position |
| Command to reference position | Return to reference configuration |

These are representative validation cases,
not recovered automated test results.

See [Control System Documentation](control_system.md)
for additional implementation details.

## 7. Multi-Servo Operation

![Multi-actuator testing](../assets/actuator_testing_detail.jpg)

Multiple servo actuators were powered and
tested simultaneously during hardware integration.

Testing considered:

- Simultaneous actuator operation.
- Electrical loading.
- Power delivery.
- Current draw.
- Compatibility of joint movements with
  the assembled mechanical structure.

The original project included current-draw
checks during simultaneous servo operation.

Numerical current measurements and power
consumption logs are not currently available.

## 8. DC Motor Testing

The two DC motors were integrated using
the L298N motor driver.

The motors provide forward and backward
locomotion through the robot's wheel assemblies.

Testing included:

- Motor rotation.
- Direction control.
- Forward and backward operation.
- RPM observations.
- Motor speed adjustments.

Motor speeds and directions were adjusted
during the physical integration process.

No external closed-loop velocity tracking
performance is claimed.

## 9. Electrical Integration Testing

![Electrical circuit architecture](../assets/circuit_diagram.png)

Electrical integration involved connecting
the Raspberry Pi, PCA9685, L298N, servo motors,
DC motors, and associated power connections.

Testing focused on:

| Subsystem | Validation Activity |
|---|---|
| Raspberry Pi | Actuator command execution |
| I2C | PWM controller communication |
| PCA9685 | Servo signal generation |
| Servo Motors | Position-command response |
| GPIO | Motor driver interfacing |
| L298N | DC motor operation |
| Power Connections | Actuator power delivery |
| Multiple Actuators | Current-draw checks |

The circuit diagram represents the original
project architecture and is not a newly
validated wiring guide.

## 10. Mechanical and Electrical Integration

![Assembled robot](../assets/robot_assembled.jpg)

The electrical and software subsystems were
integrated with the articulated mechanical
structure developed by the project team.

Integration activities included:

- Positioning actuators relative to the
  mechanical reference configuration.
- Connecting servo and DC motor wiring.
- Testing joint movement after assembly.
- Evaluating allowable joint articulation.
- Integrating onboard computing and motor drivers.
- Preparing the physical prototype for demonstration.

Mechanical CAD design and fabrication were
handled by other members of the project team.

## 11. Testing Summary

| Test Area | Documented Activity |
|---|---|
| Servo initialization | Commanded 90-degree reference positions |
| Individual servo operation | Tested actuator movement |
| Joint range of motion | Tested mechanically permitted movement |
| Angular constraints | Implemented software-defined joint limits |
| Multi-servo operation | Tested simultaneous actuation |
| Electrical loading | Conducted current-draw checks |
| DC motor operation | Tested rotational behavior |
| Motor speed | Adjusted motor speed |
| Motor direction | Tested and adjusted direction |
| Physical integration | Assembled prototype demonstrated |

The table summarizes activities documented
during the original graduate robotics project.

It does not represent a formal quantitative
test report or automated test-suite output.

## 12. Physical Robot Demonstration

![Robot demonstration](../demo/robot_demonstration_still.jpg)

The assembled prototype demonstrates the physical
integration of the following subsystems:

- Multi-joint articulated mechanical structure.
- Eight servo actuators.
- Two DC motors.
- Raspberry Pi-based embedded computing.
- Electrical wiring and motor drivers.

See the [demonstration directory](../demo/)
for available original project media.

## 13. Engineering Considerations

The physical integration process involved
several important engineering considerations.

### Mechanical Constraints

The usable range of a servo actuator depends
on its placement and the geometry of neighboring
mechanical links.

Software position limits help restrict commands
to mechanically permitted ranges.

### Electrical Loading

Operating multiple actuators simultaneously
increases the importance of adequate power
delivery and current capacity.

### Actuator Initialization

Consistent reference positions simplify
mechanical assembly and subsequent joint testing.

### Hardware-Software Integration

Correct software commands must be translated
into actuator-compatible electrical signals.

This requires coordination between the embedded
controller, communication interfaces, motor
drivers, and physical actuators.

## 14. Testing Limitations

The original source code and quantitative
experimental logs are currently unavailable.

Therefore, the following measurements are
not reported:

- Joint position tracking error.
- Control-loop frequency.
- Actuator response latency.
- Numerical current consumption.
- Joint velocity and acceleration.
- Locomotion speed and efficiency.
- Torque tracking accuracy.
- Long-duration operational reliability.

No formal controller stability analysis,
collision-free guarantees, or hard real-time
control performance is claimed.

## 15. Future Validation Opportunities

Potential future testing could include:

- Automated joint-limit boundary tests.
- Joint position tracking measurements.
- Servo response-time characterization.
- Current monitoring under different loads.
- Multi-joint trajectory validation.
- Repeatability testing.
- Motor speed feedback measurements.
- Communication fault testing.
- Extended operational reliability testing.
- Simulation-to-hardware comparison.

These are proposed future validation activities,
not completed experiments.

## 16. My Contributions

My responsibilities focused on the software
and electrical subsystems, including:

- Embedded actuator command development.
- Servo initialization.
- Joint-angle constraint implementation.
- PWM controller integration.
- I2C communication.
- GPIO and DC motor interfacing.
- Physical actuator testing.
- Electrical integration and hardware validation.

## 17. Documentation Status

This document is based on the original SnakeBot
project presentation, available photographs,
physical hardware testing, and recollection
of the implemented software.

Original source code and numerical test logs
are currently unavailable.

The photographs document the original physical
prototype and hardware testing activities.
