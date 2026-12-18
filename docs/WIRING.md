# Complete Wiring Manual

Pin-by-pin hardware reference for `Gravix_Zyro_Controller.ino` (ESP32-WROOM-32) and `Gravix_Zyro_Receiver.ino` (ESP32-S3-32E N16R8).

> **Power rule:** All modules share a common `GND` and run on **3.3 V**. Never connect a 5 V signal to an ESP32 GPIO.

## 1. ESP32-WROOM-32 Controller Master Pin Map

| ESP32 GPIO | Constant in Code | Function | Device |
|---:|---|---|---|
| `GPIO5` | `LCD_CS` | SPI Chip Select | ST7789 240×320 LCD |
| `GPIO13` | `BTN_LEFT` | Left click (`INPUT_PULLUP`) | Push Button 1 |
| `GPIO14` | `BTN_RIGHT` | Right click (`INPUT_PULLUP`) | Push Button 2 |
| `GPIO17` | `LCD_BL` | Backlight (`HIGH` = ON) | ST7789 240×320 LCD |
| `GPIO18` | `LCD_SCLK` | SPI Clock (VSPI) | ST7789 240×320 LCD |
| `GPIO19` | `LCD_MISO` | SPI MISO (VSPI) | ST7789 240×320 LCD |
| `GPIO21` | `SDA_PIN` | I2C Data (100 kHz) | CST816D + IMU + SSD1306 |
| `GPIO22` | `SCL_PIN` | I2C Clock (100 kHz) | CST816D + IMU + SSD1306 |
| `GPIO23` | `LCD_MOSI` | SPI MOSI (VSPI) | ST7789 240×320 LCD |
| `GPIO25` | `BTN_MODE` | Mode button (disabled in firmware) | Push Button 3 |
| `GPIO26` | `BTN_BACK` | Back (`Alt + Left Arrow`) | Push Button 4 |
| `GPIO27` | `LCD_DC` | SPI Data/Command | ST7789 240×320 LCD |
| `GPIO32` | `TOUCH_RST` | Touch Reset | CST816D Touch |
| `GPIO33` | `LCD_RST` | LCD Reset | ST7789 240×320 LCD |
| `GPIO34` | `TOUCH_INT` | Touch Interrupt (input-only) | CST816D Touch |
| `GPIO35` | `JOY_SW` | Joystick SW (ignored in firmware*) | Analog Joystick |
| `GPIO36` | `JOY_X` | Joystick X ADC (12-bit) | Analog Joystick |
| `GPIO39` | `JOY_Y` | Joystick Y ADC (12-bit) | Analog Joystick |

*\*`GPIO35` has no internal pull-up on ESP32, so `JOY_SW` is intentionally ignored in `Gravix_Zyro_Controller.ino` to prevent floating false clicks. Re-enable in code only if you add an external 10 kΩ pull-up resistor to 3.3 V.*

## 2. 2-Inch Touch LCD (ST7789 + CST816D)

| LCD / Touch Pin | Connect to ESP32-WROOM-32 |
|---|---|
| `VCC` | NC (if using `3V3` pin) |
| `3V3` | `3V3` |
| `GND` | `GND` |
| `MISO` | `GPIO19` |
| `MOSI` | `GPIO23` |
| `SCLK` | `GPIO18` |
| `SD_CS` | NC |
| `LCD_CS` | `GPIO5` |
| `LCD_DC` | `GPIO27` |
| `LCD_RST` | `GPIO33` |
| `LCD_BL` | `GPIO17` |
| `TP_SDA` | `GPIO21` |
| `TP_SCL` | `GPIO22` |
| `TP_INT` | `GPIO34` |
| `TP_RST` | `GPIO32` |

## 3. IMU Sensor (`0x68`, MPU6050/6500-compatible)

| IMU Pin | Connect to ESP32-WROOM-32 |
|---|---|
| `VCC` | `3V3` |
| `GND` | `GND` |
| `SDA` | `GPIO21` |
| `SCL` | `GPIO22` |
| `AD0` | `GND` (sets address `0x68`) |
| `XDA` / `XCL` / `INT` | NC |

## 4. SSD1306 128×64 OLED (`0x3C`)

| OLED Pin | Connect to ESP32-WROOM-32 |
|---|---|
| `VCC` | `3V3` |
| `GND` | `GND` |
| `SDA` | `GPIO21` |
| `SCL` | `GPIO22` |

## 5. Analog Joystick

| Joystick Pin | Connect to ESP32-WROOM-32 |
|---|---|
| `VCC` | `3V3` |
| `GND` | `GND` |
| `VRX` | `GPIO36` |
| `VRY` | `GPIO39` |
| `SW` | `GPIO35` (optional/ignored in firmware) |

## 6. Push Buttons (4 Tactile Switches)

Connect one switched side of each button to the GPIO and the other side to `GND` (`INPUT_PULLUP`: released = `HIGH`, pressed = `LOW`):

| Button | ESP32 GPIO | Function |
|---|---:|---|
| `BTN_LEFT` | `GPIO13` | Left Mouse Click |
| `BTN_RIGHT` | `GPIO14` | Right Mouse Click |
| `BTN_MODE` | `GPIO25` | Disabled in `Gravix_Zyro_Controller.ino` |
| `BTN_BACK` | `GPIO26` | Back (`Alt + Left Arrow`) |

## 7. Shared I2C Bus (`100 kHz`)

```text
GPIO21 (SDA) ──┬── CST816D Touch (0x15)
               ├── IMU Sensor    (0x68)
               └── SSD1306 OLED  (0x3C)

GPIO22 (SCL) ──┬── CST816D Touch (0x15)
               ├── IMU Sensor    (0x68)
               └── SSD1306 OLED  (0x3C)
```

## 8. ESP32-S3-32E N16R8 Receiver

No external sensors or buttons are wired to the receiver:

```text
ESP32-S3-32E N16R8 (Native USB Port) ──── USB Data Cable ──── Windows 11 PC
```

## 9. Circuit diagrams

- **Main circuit schematic**: [`circuit_image -main.png`](../circuit_image%20-main.png)
- **Circuit wiring overview**: [`circuit_image.png`](../circuit_image.png)
