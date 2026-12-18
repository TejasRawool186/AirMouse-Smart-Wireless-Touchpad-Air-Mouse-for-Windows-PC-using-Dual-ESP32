# Team Development Guide

## Source of truth

- **Controller firmware**: [`../Gravix_Zyro_Controller.ino`](../Gravix_Zyro_Controller.ino) (ESP32-WROOM-32)
- **Receiver firmware**: [`../Gravix_Zyro_Receiver.ino`](../Gravix_Zyro_Receiver.ino) (ESP32-S3-32E N16R8)

If documentation and code ever disagree, `Gravix_Zyro_Controller.ino` and `Gravix_Zyro_Receiver.ino` are the source of truth.

## Hardware & Protocol Rules

1. **GPIO changes**: Update `Gravix_Zyro_Controller.ino`, [`WIRING.md`](WIRING.md), and [`../hardware/CONNECTION_CHECKLIST.md`](../hardware/CONNECTION_CHECKLIST.md) together.
2. **Packet changes**: Keep `struct ControllerPacket` and `PACKET_VERSION` synchronized between `Gravix_Zyro_Controller.ino` and `Gravix_Zyro_Receiver.ino`, and update [`ESP_NOW_PROTOCOL.md`](ESP_NOW_PROTOCOL.md).
3. **Controls changes**: Update [`CONTROLS.md`](CONTROLS.md) and [`TEST_PLAN.md`](TEST_PLAN.md) whenever button or gesture mappings change.

## Branching & Commits

```text
main
 ├── feature/lcd-ui
 ├── feature/touchpad
 ├── feature/esp-now
 └── feature/usb-hid
```

Use concise commit messages (`feat: ...`, `fix: ...`, `docs: ...`, `test: ...`) and test on hardware before merging to `main`.
