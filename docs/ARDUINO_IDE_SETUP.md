# Arduino IDE 2 Setup Manual

Setup procedure for compiling and uploading `Gravix_Zyro_Controller.ino` and `Gravix_Zyro_Receiver.ino`.

## 1. Install Arduino IDE 2

Install Arduino IDE 2 from Arduino's official page:
- https://docs.arduino.cc/software/ide-v2/

## 2. Install the ESP32 board package

1. Open **Tools → Board → Boards Manager**.
2. Search for `esp32` and install **esp32 by Espressif Systems** (Arduino-ESP32 3.x).
3. Reference: https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html

## 3. Install required libraries

Open **Tools → Manage Libraries...** and install:

| Library | Used By |
|---|---|
| `Arduino_GFX_Library` | `Gravix_Zyro_Controller.ino` (ST7789 240×320 LCD) |
| `Adafruit GFX Library` | `Gravix_Zyro_Controller.ino` (OLED graphics base) |
| `Adafruit SSD1306` | `Gravix_Zyro_Controller.ino` (128×64 OLED at `0x3C`) |

*Note: `Gravix_Zyro_Controller.ino` reads both the **CST816D** touch controller (`0x15`) and the **IMU** (`0x68`) directly over `Wire` (I2C). No separate CST816D or MPU6050 library is required. `Gravix_Zyro_Receiver.ino` uses built-in `WiFi`, `esp_now`, `USB`, `USBHIDMouse`, and `USBHIDKeyboard` libraries.*

## 4. Board settings — Controller (`Gravix_Zyro_Controller.ino`)

- **Board**: `ESP32 Dev Module` (or your exact ESP32-WROOM-32 board)
- **Upload Speed**: `921600` (drop to `115200` if upload fails)
- **Port**: COM port of the ESP32-WROOM-32

## 5. Board settings — Receiver (`Gravix_Zyro_Receiver.ino`)

- **Board**: `ESP32S3 Dev Module` (ESP32-S3-32E N16R8)
- **USB Mode**: `USB-OTG (TinyUSB)` (required for `USBHIDMouse` / `USBHIDKeyboard`)
- **USB CDC On Boot**: `Enabled` (recommended for Serial Monitor over native USB)
- **Port**: COM port of the ESP32-S3

Reference: https://docs.espressif.com/projects/arduino-esp32/en/latest/api/usb.html

## 6. Serial Monitor (`115200` baud)

Both sketches call `Serial.begin(115200)`.

**Expected Controller startup output:**
```text
Gravix Zyro by AirNex controller starting (touchpad + joystick simultaneous)
IMU WHO_AM_I=0x70; using compatible raw register read
IMU raw data ready
Leave joystick centered for calibration.
Joystick center: 2048,2048
Keep Gravix Zyro still: calibrating gyro...
Gyro calibration samples=250 bias=...
Controller MAC: XX:XX:XX:XX:XX:XX
Controller ready
```

**Expected Receiver startup output:**
```text
Gravix Zyro by AirNex receiver starting (touchpad + joystick simultaneous)
USB HID initialized
ESP-NOW ready; waiting for controller
```
