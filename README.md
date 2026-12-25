# bipedal-bot — 6-Servo ESP32 Walking Robot Firmware

C++ firmware (PlatformIO) for a 6-servo walking robot built on ESP32.

## What's inside

- **6 actuators (`NUM_SERVOS 6` in `include/config.h`):**
  - 4 leg servos arranged in two diagonal pairs (S1 Front-Left + S2 Back-Right; S3 Front-Right + S4 Back-Left)
  - 1 slider servo (S5) for forward/backward translation
  - 1 rotator servo (S6) for left/right turning
- **Closed-loop smart servo (S3):** driven with an MX1508 H-bridge + potentiometer feedback using a PI loop (`s3_Kp = 0.55`, `s3_Ki = 0.05`, 20 kHz PWM, 10 ms loop period).
- **Non-blocking gait engine (`src/gait.cpp`, `src/servo_engine.cpp`):** 6-step diagonal-pair gait state machine (lift, swing/slide, lower, hold) driven per `loop()` tick with no `delay()` calls.
- **Telemetry & control (`src/imu.cpp`, `src/wifi_server.cpp`, `src/commands.cpp`):** IMU handling and Wi-Fi control interface paired with the Flutter controller app ([bot-controller](https://github.com/My-Mation/bot-controller)).

## Build

Open in PlatformIO (`platformio.ini`), verify GPIO pins and calibration constants (`HOME_POS`, `LIFT_POS`) in `include/config.h`, then build and flash to your ESP32 board.

> Note: This firmware uses calibrated pulse-width targets and a diagonal-pair gait state machine rather than a full inverse-kinematics trig solver.
