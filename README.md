# 1-Axis Self-Balancing Cube (Cubli) on STM32 and Simulink

![1-Axis Self-Balancing Cube Hardware](docs/images/cubli_hardware.jpg)

A one-axis reaction-wheel self-balancing cube (Cubli) built on an STM32F411RE microcontroller and programmed with native MATLAB Simulink blocks. A Nidec 24H brushless reaction wheel generates stabilizing torque around the balance edge using fused MPU6050 inertial feedback, quadrature encoder velocity damping, and an adaptive balance setpoint trim loop.

[Documentation](docs) · [Control Theory](docs/theory/dual_loop_control.md) · [Hardware Pinouts](docs/hardware/pinouts.md)

## Control Method

[![Control Method](docs/images/control_method.png)](docs/images/control_method.pdf)

- **Inner balance loop:** Runs at 200 Hz (`Ts = 0.005 s`), combining complementary-filtered roll angle error, gyroscope rate damping, and flywheel speed feedback to hold the cube upright on its edge.
- **Outer trim loop:** Integrates low-pass-filtered flywheel velocity outside a `±50 RPM` deadzone into an automatic angle setpoint offset (`±1.0 deg`) so small mechanical center-of-mass asymmetries do not saturate the reaction wheel.
- **Safety interlock:** Calibrates gyroscope zero bias for 1.5 s at startup, arms only after holding upright and nearly stationary for 0.25 s, disarms immediately on excessive tilt (`> 15 deg`) or overspeed (`> 3500 RPM`), and blanks PWM during direction reversals.

## Simulink Architecture

[![Simulink Model](docs/images/simulink_model.png)](docs/images/simulink_model.pdf)

The entire IMU initialization, complementary filtering, TIM1 quadrature speed estimation, cascade balance control, and active-low motor driving pipeline runs directly from standard Simulink blocks and custom STM32 HAL blocks inside `Cubli_1Axis_Block.slx`. Click the diagram above to view the complete multi-page schematic PDF covering all subsystems.

## Hardware

![System Schematic](Schematic.png)

| Subsystem | Component | Role |
| :--- | :--- | :--- |
| Main controller | STM32F411RE Nucleo-64 | Runs the 200 Hz real-time Simulink control model |
| Reaction flywheel | Nidec 24H404H070 brushless motor | Generates balancing reaction torque along the edge axis |
| Inertial sensor | MPU6050 (I2C1) | Measures roll acceleration and angular velocity |
| Power supply | 3S LiPo battery + XL4015 buck | Supplies 12 V motor power and regulated 5 V (`E5V`) logic power |
| Decoupling | Two 1000 uF electrolytic capacitors | Stabilizes the 12 V and 5 V rails against motor current transients |

## Quick Start

1. Open MATLAB R2024b (with Simulink and Embedded Coder Support Package for STMicroelectronics Nucleo Boards) and add `src/hal` with its subfolders to the MATLAB path.
2. Open `Cubli_1Axis_Block.slx` in Simulink.
3. Connect the STM32F411RE Nucleo-64 over USB and verify the wiring matches [Hardware Pinouts](docs/hardware/pinouts.md).
4. Build and deploy the model to the board (`Ctrl+B`), keep the cube still for 1.5 s during IMU bias calibration, then hold it near the balance point (`~ -4 deg`) for 0.25 s to engage balancing.

## Repository Layout

- `Cubli_1Axis_Block.slx`: Pure-block Simulink real-time balance controller
- `src/hal`: STM32 TIM1 quadrature encoder MATLAB System block (`EncoderBlock.m`), Simulink library, and C++ register driver
- `Schematic.png`: Full hardware wiring schematic exported from KiCad
- `docs`: Control method and Simulink diagrams (PNG and PDF), hardware pinouts, and dual-loop control notes

## Credits

The single-axis reaction-wheel cube architecture is inspired by the original Cubli research by Gajamohan et al. at ETH Zurich, with practical brushless Nidec reaction-wheel interfacing and embedded control ideas drawn from RemRC, Tom Stanton, James Bruton, Every Flavor of Robot, and BD594.
