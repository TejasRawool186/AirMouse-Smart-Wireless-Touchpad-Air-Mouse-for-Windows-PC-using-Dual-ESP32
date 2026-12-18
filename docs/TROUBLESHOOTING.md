# Troubleshooting

## 1. Upload fails / board not detected
- Use a **data-capable** USB cable (avoid charge-only cables and unpowered hubs).
- Select the correct Board and COM port in Arduino IDE.
- Hold `BOOT` while starting upload, release once flashing begins, or lower Upload Speed to `115200`.

## 2. `IMU not responding at 0x68`
- Check `VCC → 3V3`, `GND → GND`, `SDA → GPIO21`, `SCL → GPIO22`, `AD0 → GND`.
- Verify SDA/SCL are not swapped.

## 3. Touchpad not responding (`CST816D` at `0x15`)
- Check `TP_SDA → GPIO21`, `TP_SCL → GPIO22`, `TP_RST → GPIO32`, `TP_INT → GPIO34`.
- Confirm common `GND` and `3V3` power.

## 4. OLED is blank
- `Gravix_Zyro_Controller.ino` initializes the SSD1306 at address `0x3C` only. Verify your OLED module is set to `0x3C` and wired to `GPIO21`/`GPIO22`.

## 5. LCD is blank
- Check SPI pins: `SCLK=18`, `MISO=19`, `MOSI=23`, `CS=5`, `DC=27`, `RST=33`, `BL=17`.

## 6. Joystick cursor drifts
- Power-cycle the controller with the joystick untouched/centered so boot calibration (150 samples) captures the true center.

## 7. `BTN_MODE` (`GPIO25`) or `JOY_SW` (`GPIO35`) do nothing
- This is **intentional** in `Gravix_Zyro_Controller.ino`:
  - `BTN_MODE` (`GPIO25`) is disabled because the firmware runs in fixed simultaneous Touchpad + Joystick mode.
  - `JOY_SW` (`GPIO35`) is ignored because `GPIO35` has no internal pull-up and a floating pin causes false clicks.

## 8. Receiver gets no ESP-NOW packets
- Confirm both `Gravix_Zyro_Controller.ino` and `Gravix_Zyro_Receiver.ino` are flashed and both use `ESPNOW_CHANNEL = 1`, `PACKET_MAGIC = 0xC0DE`, `PACKET_VERSION = 3`.

## 9. Windows 11 does not see USB HID Mouse/Keyboard
- Ensure `Gravix_Zyro_Receiver.ino` is flashed to the **ESP32-S3** with **Tools → USB Mode → USB-OTG (TinyUSB)**.
- Plug into the ESP32-S3's **native USB port** (not a UART-only port).
