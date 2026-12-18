# Controls and User Behavior

`Gravix_Zyro_Controller.ino` and `Gravix_Zyro_Receiver.ino` operate in a **fixed simultaneous Touchpad + Joystick mode** (`MODE_TOUCHPAD = 0`). There is no mode switching.

## 1. Controller inputs (`Gravix_Zyro_Controller.ino`)

| Input | Pin / Bus | Packet Field / Bit | Behavior |
|---|---|---|---|
| **Left Click (`BTN_LEFT`)** | `GPIO13` | `buttons` bit `0` | Left mouse press/release (28 ms debounce) |
| **Right Click (`BTN_RIGHT`)** | `GPIO14` | `buttons` bit `1` | Right mouse press/release (28 ms debounce) |
| **Mode Button (`BTN_MODE`)** | `GPIO25` | — | **Intentionally disabled** in `readButtons()` |
| **Back Button (`BTN_BACK`)** | `GPIO26` | `buttons` bit `3` | Sends `Alt + Left Arrow` (browser/window Back) |
| **Joystick X (`JOY_X`)** | `GPIO36` | `joyX` (`-1000..1000`) | Simultaneous cursor X movement (squared curve) |
| **Joystick Y (`JOY_Y`)** | `GPIO39` | `joyY` (`-1000..1000`) | Simultaneous cursor Y movement (squared curve) |
| **Joystick Switch (`JOY_SW`)** | `GPIO35` | — | **Intentionally ignored** (GPIO35 has no internal pull-up) |
| **Touchpad (CST816D)** | I2C `0x15` | `touchActive`, `touchX`, `touchY` | Relative cursor move (`TOUCH_GAIN = 1.25f`) + tap-to-click |
| **Touch Gestures (CST816D)** | I2C `0x15` | `gesture` | Edge-triggered Windows shortcuts / clicks |
| **IMU Gyroscope** | I2C `0x68` | `gyroX`, `gyroY`, `gyroZ` | Read & transmitted in packet (not mapped to cursor in `loop()`) |

## 2. Touchpad & Tap-to-Click

- Touch coordinates are landscape-transformed on the controller: `touchX` in `0..319`, `touchY` in `0..239`.
- Moving a finger moves the Windows cursor with `TOUCH_GAIN = 1.25f` and a jump filter (`TOUCH_JUMP_LIMIT = 55` px).
- Lifting a finger after `< 260 ms` and `<= 8 px` of total travel triggers a **Left Mouse Click** (`Mouse.click(MOUSE_LEFT)`).

## 3. CST816D Gesture Shortcuts (`Gravix_Zyro_Receiver.ino`)

| Gesture Code | Windows Action |
|---|---|
| `0x01` | `Win + Tab` (Task View) |
| `0x02` | `Win + D` (Show Desktop) |
| `0x03` | `Alt + Left Arrow` (Back) |
| `0x04` | `Alt + Right Arrow` (Forward) |
| `0x0B` | Left Mouse Click |
| `0x0C` | Right Mouse Click |

*(Verify observed gesture codes on your exact CST816D panel.)*

## 4. Joystick

- Boot calibration averages 150 samples to find `joyCenterX` and `joyCenterY`.
- Deadzone is `180` ADC counts; output is normalized to `-1000..1000`.
- Receiver applies a squared curve (`copysignf(x*x, x) * JOY_SPEED`, where `JOY_SPEED = 5.0f`) for fine control near center.

## 5. Startup Calibration

At boot on the controller:
1. Keep the **joystick centered** (150-sample calibration).
2. Keep the **controller still** (250-sample gyro bias calibration if IMU responds at `0x68`).
3. Once `Controller ready` prints, ESP-NOW transmission begins at ~100 Hz.
