# System Architecture

## 1. Functional blocks

```mermaid
flowchart TB
  subgraph TX[ESP32-WROOM-32 Controller — Gravix_Zyro_Controller.ino]
    LCD[ST7789 240x320 LCD + CST816D Touch]
    IMU[IMU 0x68 raw I2C]
    OLED[SSD1306 128x64 OLED]
    JOY[Analog Joystick X/Y]
    BTN[Physical Buttons: Left, Right, Back]
    MCU[Input processing + boot calibration]
    PACKET[ControllerPacket v3]
    LCD --> MCU
    IMU --> MCU
    OLED <--> MCU
    JOY --> MCU
    BTN --> MCU
    MCU --> PACKET
  end

  PACKET --> RADIO[ESP-NOW Channel 1 — ~100 Hz]

  subgraph RX[ESP32-S3-32E N16R8 Receiver — Gravix_Zyro_Receiver.ino]
    RADIO --> RXPACKET[Packet validation + 350 ms watchdog]
    RXPACKET --> HID[USBHIDMouse + USBHIDKeyboard]
  end

  HID --> PC[Windows 11 PC]
```

## 2. Controller responsibilities (`Gravix_Zyro_Controller.ino`)

The ESP32-WROOM-32 controller firmware:

- initializes GPIO buttons (`INPUT_PULLUP`), touch reset (`GPIO32`), and 12-bit ADC (`ADC_11db`) for joystick X/Y;
- initializes the shared I2C bus (`GPIO21` SDA, `GPIO22` SCL) at **100 kHz**;
- resets and wakes the IMU at `0x68` via raw I2C registers (`WHO_AM_I=0x70`, DLPF ~21 Hz, gyro ±500 dps, accel ±4 g);
- initializes the SSD1306 OLED at `0x3C` and the ST7789 240×320 TFT LCD (VSPI at 27 MHz, backlight `GPIO17`);
- calibrates joystick center (150 samples) and gyroscope bias (250 samples) at boot;
- reads buttons, CST816D touch coordinates/gestures, joystick X/Y, and gyro X/Y/Z every **10 ms** (~100 Hz);
- broadcasts `ControllerPacket` (`magic=0xC0DE`, `version=3`) via ESP-NOW on Channel 1;
- refreshes both LCD and OLED status displays every 500 ms and prints Serial debug logs every 1000 ms.

## 3. Receiver responsibilities (`Gravix_Zyro_Receiver.ino`)

The ESP32-S3-32E N16R8 receiver firmware:

- initializes native USB HID (`USBHIDMouse`, `USBHIDKeyboard`, `USB.begin()`);
- initializes ESP-NOW on Channel 1 with a thread-safe `portMUX_TYPE` receive buffer;
- validates packet length, `magic == 0xC0DE`, `version == 3`, `mode <= MODE_AIR_MOUSE`, and increasing `sequence`;
- enforces a **350 ms disconnect watchdog** that calls `releaseAllInputs()` if no packet arrives;
- runs in **fixed simultaneous Touchpad + Joystick mode** (`MODE_TOUCHPAD = 0`);
- debounces physical Left/Right buttons (28 ms), maps Back button to `Alt + Left Arrow`, converts touchpad deltas and taps, applies squared-curve joystick cursor movement, and executes CST816D gesture shortcuts.

*(Note: `processAirMouse()` is implemented in `Gravix_Zyro_Receiver.ino` for gyro-based cursor movement, but is intentionally not called in `loop()` in this final Touchpad + Joystick configuration.)*

## 4. Failure boundaries

| Failure | Expected containment |
|---|---|
| OLED missing | Controller continues (`oledReady = false`) |
| IMU missing | Controller continues without gyro data (`imuReady = false`) |
| CST816D read error | `touchActive` resets to `false`; joystick and buttons continue |
| ESP-NOW init failure | Controller/receiver logs error to Serial |
| Wireless link lost (>350 ms) | Receiver calls `releaseAllInputs()` to release held buttons/keys |
| USB disconnected | Receiver cannot send HID events until re-enumerated |
