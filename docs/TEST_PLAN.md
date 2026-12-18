# Verification Test Plan

Use this checklist to verify `Gravix_Zyro_Controller.ino` and `Gravix_Zyro_Receiver.ino`.

## Hardware tests

- [ ] All modules share a common `GND` and `3V3` rail.
- [ ] LCD `SD_CS` is NC; `VCC` is NC (when powered via `3V3`).
- [ ] IMU `AD0` is tied to `GND` (`0x68`).
- [ ] `BTN_LEFT` (`GPIO13`), `BTN_RIGHT` (`GPIO14`), `BTN_BACK` (`GPIO26`) wired to `GND`.
- [ ] Joystick `VRX` (`GPIO36`) and `VRY` (`GPIO39`) connected.

## Controller boot tests (`Gravix_Zyro_Controller.ino`)

- [ ] Serial output starts at `115200` baud.
- [ ] IMU reports `WHO_AM_I` (e.g. `0x70`) and `IMU raw data ready`.
- [ ] OLED (`0x3C`) and ST7789 LCD (`240×320`) display status.
- [ ] Startup joystick calibration and gyro calibration complete.
- [ ] `Controller ready` prints and ESP-NOW broadcasts at ~100 Hz.

## Input tests

- [ ] Touchpad moves cursor (`touchX` 0–319, `touchY` 0–239) and tap (<260 ms, ≤8 px) left-clicks.
- [ ] Joystick moves cursor simultaneously with touchpad.
- [ ] `BTN_LEFT` (`GPIO13`) performs left click/hold.
- [ ] `BTN_RIGHT` (`GPIO14`) performs right click/hold.
- [ ] `BTN_BACK` (`GPIO26`) triggers `Alt + Left Arrow`.
- [ ] CST816D gestures (`0x01`, `0x02`, `0x03`, `0x04`, `0x0B`, `0x0C`) trigger expected actions.

## Receiver & Windows 11 tests (`Gravix_Zyro_Receiver.ino`)

- [ ] ESP32-S3 enumerates as a native USB HID Mouse + Keyboard on Windows 11.
- [ ] Serial Monitor shows `RX=... seq=...` incrementing.
- [ ] Powering off the controller triggers `Controller timeout; releasing HID inputs` within 350 ms and releases all held buttons/keys.
