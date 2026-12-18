# Gravix Zyro by AirNex — Dual-ESP32 Wireless Touchpad & Controller

A dual-ESP32 wireless controller (**Gravix Zyro by AirNex**) that combines a capacitive touch display, analog joystick, physical mouse/navigation buttons, and an IMU sensor on a handheld **ESP32-WROOM-32** controller, streaming inputs over ESP-NOW to an **ESP32-S3-32E N16R8** native USB HID receiver for Windows 11.

## Final Firmware

| Role | Target Board | Firmware File |
|---|---|---|
| **Controller (Transmitter)** | ESP32-WROOM-32 | [`Gravix_Zyro_Controller.ino`](Gravix_Zyro_Controller.ino) |
| **Receiver (USB HID)** | ESP32-S3-32E N16R8 | [`Gravix_Zyro_Receiver.ino`](Gravix_Zyro_Receiver.ino) |

Both sketches run in **fixed simultaneous Touchpad + Joystick mode** (`MODE_TOUCHPAD = 0`) at ~100 Hz over ESP-NOW Channel 1.

## System overview

```mermaid
flowchart LR
    A[2-inch Touch LCD\nST7789 + CST816D]
    B[IMU 0x68\nMPU6050/6500-compatible]
    C[SSD1306 OLED\n128x64]
    D[Analog Joystick\nX/Y]
    E[Physical Buttons\nLeft / Right / Back]
    F[ESP32-WROOM-32\nGravix_Zyro_Controller.ino]
    G[ESP-NOW\n2.4 GHz Ch 1]
    H[ESP32-S3-32E N16R8\nGravix_Zyro_Receiver.ino]
    I[Native USB HID\nMouse + Keyboard]
    J[Windows 11 PC]

    A --> F
    B --> F
    F --> C
    D --> F
    E --> F
    F --> G --> H --> I --> J
```

## Circuit diagrams

### Main circuit schematic
![Main Circuit Schematic](circuit_image%20-main.png)

### Circuit wiring & modules
![Circuit Wiring Diagram](circuit_image.png)

## Repository map

```text
AirMouse/
├── README.md
├── LICENSE
├── .gitignore
├── Gravix_Zyro_Controller.ino           # Final ESP32-WROOM-32 controller firmware
├── Gravix_Zyro_Receiver.ino             # Final ESP32-S3 USB HID receiver firmware
├── circuit_image -main.png
├── circuit_image.png
├── docs/
│   ├── ARDUINO_IDE_SETUP.md
│   ├── ARCHITECTURE.md
│   ├── BUILD_AND_FLASH.md
│   ├── CONTROLS.md
│   ├── ESP_NOW_PROTOCOL.md
│   ├── GITHUB_SETUP.md
│   ├── TEAM_GUIDE.md
│   ├── TEST_PLAN.md
│   ├── TROUBLESHOOTING.md
│   └── WIRING.md
└── hardware/
    └── CONNECTION_CHECKLIST.md
```

## Quick start

1. Install **Arduino IDE 2** and the Espressif `esp32` board package.
2. Install the required libraries listed in [`docs/ARDUINO_IDE_SETUP.md`](docs/ARDUINO_IDE_SETUP.md).
3. Wire the controller according to [`docs/WIRING.md`](docs/WIRING.md).
4. Flash [`Gravix_Zyro_Controller.ino`](Gravix_Zyro_Controller.ino) to the **ESP32-WROOM-32** controller.
5. Flash [`Gravix_Zyro_Receiver.ino`](Gravix_Zyro_Receiver.ino) to the **ESP32-S3-32E N16R8** receiver with Native USB HID enabled.
6. Plug the ESP32-S3 native USB port into Windows 11 and verify using [`docs/TEST_PLAN.md`](docs/TEST_PLAN.md).

## Core hardware

### Controller (`Gravix_Zyro_Controller.ino` — ESP32-WROOM-32)
- **ST7789 240×320 TFT LCD** (SPI VSPI: SCLK 18, MISO 19, MOSI 23, CS 5, DC 27, RST 33, BL 17)
- **CST816D Capacitive Touch** (I2C `0x15`: SDA 21, SCL 22, INT 34, RST 32)
- **SSD1306 128×64 OLED** (I2C `0x3C`: SDA 21, SCL 22)
- **IMU Sensor** (I2C `0x68`, `WHO_AM_I=0x70`, MPU6050/6500-compatible raw register read)
- **2-Axis Analog Joystick** (`JOY_X=36`, `JOY_Y=39`; `JOY_SW=35` intentionally disabled without external 10 kΩ pull-up)
- **4 Physical Push Buttons** (`BTN_LEFT=13`, `BTN_RIGHT=14`, `BTN_BACK=26`; `BTN_MODE=25` intentionally disabled)

### Receiver (`Gravix_Zyro_Receiver.ino` — ESP32-S3-32E N16R8)
- **ESP32-S3-32E N16R8** with native USB device support (`USBHIDMouse` + `USBHIDKeyboard`)
- USB data cable to Windows 11 PC

## Documentation

- [Arduino IDE setup](docs/ARDUINO_IDE_SETUP.md)
- [Complete wiring manual](docs/WIRING.md)
- [Build and flash procedure](docs/BUILD_AND_FLASH.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Controls and user behavior](docs/CONTROLS.md)
- [ESP-NOW packet protocol](docs/ESP_NOW_PROTOCOL.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Verification test plan](docs/TEST_PLAN.md)
- [Team/developer guide](docs/TEAM_GUIDE.md)
- [GitHub setup](docs/GITHUB_SETUP.md)
- [Physical connection checklist](hardware/CONNECTION_CHECKLIST.md)
