# Dual-Loop Balance Control & Safety Logic

The entire estimation and control pipeline in `Cubli_1Axis_Block.slx` executes deterministically at **200 Hz** (`Ts = 0.005 s`) on the STM32F411RE.

## 1. IMU Initialization & Sensor Fusion (`Sensor_MPU6050`)

- **Startup configuration (`MPU6050_Init`):** Executes once on reset (`Initialize` event), writing `0x00` to `PWR_MGMT_1` (`0x6B`) to wake the sensor and `0x03` to `CONFIG` (`0x1A`) for a `44 Hz` Digital Low-Pass Filter (DLPF).
- **Zero-bias calibration (`Gyro_Bias_Calib`):** Averages the first **300 samples** (`1.5 s` at 200 Hz) of raw X-axis gyroscope readings while the cube is stationary, then freezes the bias offset and asserts `IMU_Ready`.
- **Health validation:** Checks I2C read status (`Status == 0`) and verifies non-zero accelerometer magnitude (`|Ay| + |Az| > 1000` raw counts) before asserting `Ready_OK`.
- **Filtering & fusion:** Gyro rate is scaled by `1/131` deg/s (`±250 deg/s` range) and smoothed with a discrete first-order low-pass filter:

  `H_gyro(z) = 0.45 / (1 - 0.55 z^-1)`

  The roll angle is computed in `Complementary_Filter` (seeded with `Atan2(Ay, Az)` until calibration completes):

  `theta[k] = 0.99 * (theta[k-1] + rate_dps[k] * 0.005) + 0.01 * theta_acc[k]`

## 2. Flywheel Velocity Estimation (`Encoder_TIM1`)

- Hardware timer `TIM1` (`PA8`/`PA9`) runs in 4x quadrature encoder mode (`16-bit` unsigned counter `CNT`).
- Each 5 ms step computes wrap-safe signed displacement across the `65536` rollover boundary:

  `delta_cnt = mod(cnt[k] - cnt[k-1] + 32768, 65536) - 32768`

- `delta_cnt` is scaled by `Count_To_RPM = 30`, clamped to `±6000 RPM` against single-sample spikes, and filtered with:

  `H_rpm(z) = 0.25 / (1 - 0.75 z^-1)`

## 3. Inner PD + Flywheel Damping Loop (`Cascade_Controller`)

Let the nominal upright setpoint be `Angle_Ref = -3.98 deg`, yielding tilt error `theta_err = Angle_Deg - Angle_Ref`. Subtracting the slow outer trim offset gives the effective error `e = theta_err - theta_trim`:

`u_raw = -(Kp * e + Kd * Rate_DPS) - Kw * Wheel_RPM`

Default tuned gains in `Cubli_1Axis_Block.slx`:
- `Kp = 46` (proportional tilt stiffness)
- `Kd = 2.5` (gyro angular rate damping)
- `Kw = 0.045` (flywheel speed damping to pull reaction-wheel momentum back toward zero)

The raw command is saturated to `[-95, 95]` and gated by the `Running` flag from `Auto_Arm_Logic`.

## 4. Outer Auto-Angle Trim Loop (`Auto_Angle_Trim`)

Static center-of-mass misalignment causes a conventional PD controller to lean slightly off true balance and continuously accelerate the flywheel until saturation. To remove steady-state wheel drift:

1. `Wheel_RPM` passes through a slow low-pass filter: `H_slow(z) = 0.02 / (1 - 0.98 z^-1)`.
2. A `±50 RPM` deadzone ignores small oscillations around zero speed.
3. The deadzoned speed is scaled by `Ki_Outer_Auto = 0.00002` and integrated only when all three anti-windup conditions hold:
   - Controller is active (`Running == 1`)
   - Tilt is near upright (`|theta_err| < 3.0 deg`)
   - Previous motor command was unsaturated (`|u[k-1]| < 60`)
4. The integrated trim angle `theta_trim` is clamped within `±1.0 deg`.

## 5. Safety Interlock (`Auto_Arm_Logic`) & Motor Driver (`Nidec_Driver`)

- **Arming:** Balancing latches ON (`Running = 1`) only after `Ready_OK == 1`, `|theta_err| <= 2.5 deg`, `|Rate_DPS| <= 25 deg/s`, and `|Wheel_RPM| <= 150 RPM` hold continuously for **50 consecutive samples** (`0.25 s`).
- **Immediate disarm:** Latches OFF (`Running = 0`) if `Ready_OK == 0`, `|theta_err| > 15 deg`, or `|Wheel_RPM| > 3500 RPM`.
- **PWM mapping & reversal blanking:** Active commands `[0..95]` map linearly to active-low duty cycle `95 - (90/95) * |Cmd|` (`95%` minimum torque down to `5%` maximum torque). When `DIR` (`PC7`) flips sign, `PWM` (`PB10`) is forced to `100%` (inactive) for one 5 ms control period to protect the Nidec driver bridge.
