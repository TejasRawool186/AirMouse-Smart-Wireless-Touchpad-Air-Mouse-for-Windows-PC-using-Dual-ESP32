# ESP-NOW Packet Protocol

The controller (`Gravix_Zyro_Controller.ino`) and receiver (`Gravix_Zyro_Receiver.ino`) communicate over **ESP-NOW Channel 1** using a fixed binary struct `ControllerPacket` (broadcast to `FF:FF:FF:FF:FF:FF`).

## 1. Packet definition

```cpp
struct ControllerPacket {
  uint16_t magic;       // 0xC0DE
  uint8_t version;      // 3
  uint8_t mode;         // 0 = MODE_TOUCHPAD (fixed combined mode)
  uint8_t buttons;      // Bitfield (see below)
  uint8_t touchActive;  // 1 if finger detected, 0 otherwise
  uint8_t gesture;      // CST816D gesture event (0 if none/unchanged)
  uint16_t touchX;      // 0..319
  uint16_t touchY;      // 0..239
  int16_t joyX;         // -1000..1000
  int16_t joyY;         // -1000..1000
  int16_t gyroX;        // milli-rad/s
  int16_t gyroY;        // milli-rad/s
  int16_t gyroZ;        // milli-rad/s
  uint32_t sequence;    // Monotonically increasing packet counter
};
```

## 2. Button bitfield (`buttons`)

| Bit | Pin | Meaning |
|---:|---|---|
| `0` | `GPIO13` (`BTN_LEFT`) | Left mouse button |
| `1` | `GPIO14` (`BTN_RIGHT`) | Right mouse button |
| `2` | `GPIO25` (`BTN_MODE`) | Unused (disabled in `readButtons()`) |
| `3` | `GPIO26` (`BTN_BACK`) | Back (`Alt + Left Arrow`) |

## 3. Timing & Watchdog

- **Controller send rate**: every `10,000 µs` (**~100 Hz**).
- **Receiver validation**: checks `len == sizeof(ControllerPacket)`, `magic == 0xC0DE`, `version == 3`, `mode <= 2`, and `p.sequence != lastSequence`.
- **Receiver timeout**: if no valid packet is received for **350 ms**, `releaseAllInputs()` releases all held mouse buttons and keyboard keys.
