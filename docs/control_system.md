
# Joint-Level Motion Control

## 1. Control Problem

The SnakeBot platform contains eight servo-controlled
rotational coordinates arranged along perpendicular
pitch and yaw axes.

Although the servo actuators have a nominal angular
range of 180 degrees, the assembled mechanical
structure restricts the usable joint ranges.

The software therefore needs to generate actuator
position commands that respect these mechanical
constraints.

## 2. Joint-Space Representation

The eight commanded servo positions can be represented
using the joint-space vector:

$$
\mathbf{q}_d =
[q_1,q_2,q_3,q_4,q_5,q_6,q_7,q_8]^T
$$

Each element represents a desired angular position
for an individual servo actuator.

The perpendicular joint arrangement supports:

- Pitch: Vertical link articulation.
- Yaw: Lateral body articulation.

![Joint configuration](../assets/joint_configuration.png)

## 3. Joint-Level Command Pipeline

```mermaid
flowchart TD
    A[Desired Joint Position] --> B[Joint Limit Validation]
    B --> C[Permitted Position Command]
    C -->|I2C| D[PCA9685 PWM Controller]
    D --> E[Servo Actuator]
    E --> F[Physical Joint Articulation]
```

The Raspberry Pi generates actuator commands,
applies angular constraints, and communicates
with the PWM controller.

## 4. Software-Enforced Joint Limits

The control software restricts servo movement
to the permitted mechanical range.

For each joint:

$$
q_{\min,i} \leq q_{\mathrm{cmd},i} \leq q_{\max,i}
$$

A standard mathematical formulation of this
constraint is position-command saturation:

$$
q_{\mathrm{cmd},i} =
\min\left(
\max(q_{\mathrm{desired},i},q_{\min,i}),
q_{\max,i}
\right)
$$

The purpose is to reduce the risk of mechanical
interference and commands beyond the available
joint range.

### Representative Implementation

The following example illustrates joint-command
clamping. It is explanatory code rather than
the recovered original source code.

```python
def enforce_joint_limits(
    target_angle: float,
    min_angle: float,
    max_angle: float
) -> float:

    if min_angle > max_angle:
        raise ValueError("Invalid joint limits")

    return max(
        min_angle,
        min(target_angle, max_angle)
    )
```

For an illustrative joint range of 45 to 135 degrees:

| Requested Angle | Resulting Command |
|---:|---:|
| 20 degrees | 45 degrees |
| 60 degrees | 60 degrees |
| 90 degrees | 90 degrees |
| 120 degrees | 120 degrees |
| 160 degrees | 135 degrees |

These values demonstrate the control principle.
They are not the original calibrated joint limits.

## 5. PWM-Based Position Commanding

The PCA9685 generates servo control signals
corresponding to desired angular positions.

A common linear angle-to-pulse-width mapping is:

$$
p(\theta) =
p_{\min} +
\frac{\theta-\theta_{\min}}
{\theta_{\max}-\theta_{\min}}
(p_{\max}-p_{\min})
$$

where:

- $\theta$ is the desired servo angle.
- $p(\theta)$ is the corresponding pulse width.
- $p_{\min}$ and $p_{\max}$ are calibrated
  pulse-width boundaries.

This formulation explains the relationship between
position commands and servo actuation.

The original pulse-width calibration parameters
are currently unavailable.

## 6. Servo Initialization

The servo actuators were initialized to a
90-degree reference position before mechanical
joint attachment.

This established a consistent starting
configuration for actuator integration.

It represents commanded position initialization
rather than sensor-based homing.

## 7. DC Motor Control

The DC motor subsystem uses GPIO-based commands
through the L298N motor driver.

The implemented functionality included motor
direction and speed adjustment.

A common PWM speed-command representation is:

$$
D = \frac{t_{\mathrm{on}}}{T}\times100\%
$$

where $D$ represents the PWM duty cycle.

Motor speed depends on the applied drive voltage,
load, friction, and actuator characteristics.

No external closed-loop velocity tracking
performance is claimed.

## 8. Control Scope

The implemented software operates at the actuator
command level:

- Individual servo position commands.
- Software-enforced angular constraints.
- Servo initialization.
- DC motor direction and speed commands.

The servo actuators contain their own internal
position regulation mechanisms.

The project did not involve implementing a custom
low-level feedback controller, torque controller,
impedance controller, or whole-body controller.

Software joint limits restrict individual commands
but do not guarantee collision-free configurations
or complete hardware safety.

## 9. Documentation Status

The original source code and exact per-joint
angular limits are currently unavailable.

The mathematical formulations and code examples
explain the control concepts underlying the
project rather than reproducing the original
implementation.

## Related Documentation

- [Hardware Architecture](hardware.md)
- [Physical Hardware Testing](testing.md)
