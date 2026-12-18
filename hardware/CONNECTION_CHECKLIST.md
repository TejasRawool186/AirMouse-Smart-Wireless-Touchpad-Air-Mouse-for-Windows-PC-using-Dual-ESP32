# Physical Connection Checklist

Use this checklist while assembling the **Gravix Zyro** controller (`Gravix_Zyro_Controller.ino`).

## Power (3.3 V common rail)

- [ ] ESP32 `3V3` → LCD `3V3`
- [ ] ESP32 `3V3` → IMU `VCC`
- [ ] ESP32 `3V3` → OLED `VCC`
- [ ] ESP32 `3V3` → Joystick `VCC`
- [ ] LCD `VCC` → NC
- [ ] All modules share ESP32 `GND`

## 2-Inch Touch LCD (ST7789 + CST816D)

- [ ] `MISO` → `GPIO19`
- [ ] `MOSI` → `GPIO23`
- [ ] `SCLK` → `GPIO18`
- [ ] `SD_CS` → NC
- [ ] `LCD_CS` → `GPIO5`
- [ ] `LCD_DC` → `GPIO27`
- [ ] `LCD_RST` → `GPIO33`
- [ ] `LCD_BL` → `GPIO17`
- [ ] `TP_SDA` → `GPIO21`
- [ ] `TP_SCL` → `GPIO22`
- [ ] `TP_INT` → `GPIO34`
- [ ] `TP_RST` → `GPIO32`

## IMU (`0x68`)

- [ ] `SDA` → `GPIO21`
- [ ] `SCL` → `GPIO22`
- [ ] `AD0` → `GND`
- [ ] `XDA` / `XCL` / `INT` → NC

## SSD1306 OLED (`0x3C`)

- [ ] `SDA` → `GPIO21`
- [ ] `SCL` → `GPIO22`

## Analog Joystick

- [ ] `VRX` → `GPIO36`
- [ ] `VRY` → `GPIO39`
- [ ] `SW` → `GPIO35` *(ignored in `Gravix_Zyro_Controller.ino` unless external 10 kΩ pull-up is added)*

## Push Buttons

- [ ] `BTN_LEFT` → `GPIO13` + `GND`
- [ ] `BTN_RIGHT` → `GPIO14` + `GND`
- [ ] `BTN_MODE` → `GPIO25` + `GND` *(disabled in `Gravix_Zyro_Controller.ino`)*
- [ ] `BTN_BACK` → `GPIO26` + `GND`

## Final Inspection

- [ ] No 5 V signal connected to any 3.3 V GPIO.
- [ ] No short between `3V3` and `GND`.
