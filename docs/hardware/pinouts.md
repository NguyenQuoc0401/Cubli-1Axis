# Hardware Pinouts & Wiring

All control signals connect directly to the STM32F411RE Nucleo-64 morpho and Arduino headers. Ensure a common ground (`GND`) is shared across the 3S LiPo battery, XL4015 buck converter, Nucleo-64, Nidec 24H404H070 motor, and MPU6050 module before applying motor power.

## STM32F411RE Pin Mapping

| Signal | STM32 Pin | Nucleo Header | Direction | Peripheral / Settings | Connected Module |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `I2C1_SCL` | `PB8` | `D15` (`CN10_3`) | Bidirectional | I2C1 (`100 kHz`, address `0x68`) | MPU6050 `SCL` |
| `I2C1_SDA` | `PB9` | `D14` (`CN10_5`) | Bidirectional | I2C1 (`100 kHz`, address `0x68`) | MPU6050 `SDA` |
| `ENC_A` | `PA8` | `D7` (`CN10_23`) | Input | `TIM1_CH1` (x4 quadrature, internal pull-up) | Nidec `EN_A` (Pin 7) |
| `ENC_B` | `PA9` | `D8` (`CN10_21`) | Input | `TIM1_CH2` (x4 quadrature, internal pull-up) | Nidec `EN_B` (Pin 8) |
| `MOTOR_PWM` | `PB10` | `D6` (`CN10_25`) | Output | `20 kHz` PWM, active-low (`100%` = stop, `5%` = max) | Nidec `PWM` (Pin 4) |
| `MOTOR_DIR` | `PC7` | `D9` (`CN10_19`) | Output | Digital GPIO (`0` / `1`) | Nidec `DIR` (Pin 5) |
| `MOTOR_BRAKE` | `PC8` | `CN10_2` | Output | Digital GPIO (`1` = run, `0` = brake/stop) | Nidec `BRAKE` (Pin 3) |

## Power Architecture

| Rail | Voltage | Source | Load |
| :--- | :--- | :--- | :--- |
| Motor bus (`12V`) | `11.1–12.6 V` | 3S LiPo battery via DPST switch + `1000 uF` cap | Nidec 24H404H070 `12V` (`Pin 1`) & `XL4015` `Vin(+)` |
| Logic 5 V (`5V`) | `5.0 V` | `XL4015` buck output + `1000 uF` cap | Nucleo-64 `E5V` (`CN7_6`, JP5 set to `E5V`) |
| Logic 3.3 V (`3.3V`) | `3.3 V` | Nucleo-64 onboard LDO (`+3V3`, `CN7_16`) | MPU6050 `VCC` & Nidec internal encoder pull-up (`Pin 6`) |

## Notes

- **Encoder Index Pin (`PA4`):** Reserved in `src/hal/src/soc_stm_encoder.cpp` for optional Z-index pulse capture; left unconnected for the 1-axis Cubli since `Encoder_TIM1` only uses `EncoderCount` (`PA8` and `PA9`).
- **Active-Low PWM Convention:** On the Nidec 24H404H070 integrated driver, `100%` duty keeps the motor unpowered, while pulling the PWM line low increases torque. During idle or controller disarm, `Cubli_1Axis_Block.slx` drives `PWM = 100%` and `PC8 = 0`.
