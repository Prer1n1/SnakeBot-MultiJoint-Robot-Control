
# Physical Hardware Testing

## Testing Overview

Hardware validation was performed during the
development and integration of the physical
SnakeBot prototype.

The original project presentation documents
servo initialization, joint range-of-motion
testing, simultaneous actuator operation,
current-draw checks, and DC motor testing.

![Actuator testing](../assets/actuator_testing.jpg)

## 1. Servo Initialization

All servo motors were commanded to a 90-degree
reference position before attaching the
mechanical joints.

The purpose was to establish consistent actuator
reference positions during assembly.

## 2. Joint Range-of-Motion Testing

After attaching the mechanical links, the
available joint movement ranges were tested.

The testing focused on the physical motion
permitted by the perpendicular servo arrangement
and neighboring mechanical links.

Software angular constraints were introduced
to restrict position commands to permitted ranges.

The original numerical joint limits are
currently unavailable.

## 3. Simultaneous Actuator Testing

![Multi-actuator testing](../assets/actuator_testing_detail.jpg)

The servo motors were powered simultaneously
to evaluate electrical loading and current draw.

The original project documentation records
this testing activity, but numerical current
measurements are no longer available.

## 4. DC Motor Testing

The DC motors were tested to understand their
rotational behavior and operating speed.

Testing included:

- Motor rotation and RPM observations.
- Speed adjustments.
- Direction adjustments.

These activities supported the integration of
the wheeled locomotion subsystem.

## 5. Validation Summary

| Test | Documented Activity |
|---|---|
| Servo initialization | Commanded 90-degree reference position |
| Joint articulation | Range of motion tested |
| Joint constraints | Software angular limits implemented |
| Multi-servo operation | Simultaneous actuator operation tested |
| Electrical loading | Current-draw checks conducted |
| DC motors | Rotational behavior evaluated |
| Motor operation | Speed and direction adjusted |

This table summarizes original project activities.
It is not a recovered automated test report.

## 6. Integrated Prototype

![Physical robot](../assets/robot_assembled.jpg)

The physical prototype integrated the mechanical
structure, servo actuators, DC motors, embedded
controller, and electrical subsystems.

Additional demonstration media is available
in the [demo directory](../demo/).

## 7. Measurement Limitations

The original numerical test logs are unavailable.

Consequently, this repository does not report:

- Joint position tracking error.
- Actuator response latency.
- Control-loop frequency.
- Current consumption measurements.
- Locomotion speed or efficiency.
- Quantitative controller stability results.

The documentation preserves the available evidence
of physical hardware implementation and testing.
