# Build and Flash Procedure

> **Arduino IDE folder note:** Arduino IDE requires a `.ino` file to live in a folder with the same name when opening directly. When opening `Gravix_Zyro_Controller.ino` or `Gravix_Zyro_Receiver.ino`, Arduino IDE will offer to create the matching sketch folder automatically—or you can copy the file into a temporary sketch folder to compile/upload.

## A. Controller (`Gravix_Zyro_Controller.ino` — ESP32-WROOM-32)

1. Complete all wiring in [`WIRING.md`](WIRING.md) before powering on.
2. Connect the ESP32-WROOM-32 to your PC with a **data-capable** USB cable.
3. In Arduino IDE:
   - **Tools → Board** → `ESP32 Dev Module`
   - **Tools → Port** → select the WROOM-32 COM port
4. Open [`../Gravix_Zyro_Controller.ino`](../Gravix_Zyro_Controller.ino), click **Verify**, then **Upload**.
   *(Hold `BOOT` if the board waits for download mode.)*
5. Open **Serial Monitor** at `115200` baud.
6. During boot calibration:
   - Keep the **joystick centered**.
   - Keep the **controller still** until `Controller ready` appears.

## B. Receiver (`Gravix_Zyro_Receiver.ino` — ESP32-S3-32E N16R8)

1. Connect the ESP32-S3-32E N16R8 to your PC via USB.
2. In Arduino IDE:
   - **Tools → Board** → `ESP32S3 Dev Module`
   - **Tools → USB Mode** → `USB-OTG (TinyUSB)`
   - **Tools → USB CDC On Boot** → `Enabled`
   - **Tools → Port** → select the ESP32-S3 COM port
3. Open [`../Gravix_Zyro_Receiver.ino`](../Gravix_Zyro_Receiver.ino), click **Verify**, then **Upload**.
4. Plug the ESP32-S3 **native USB port** into your Windows 11 PC.
5. Verify **USB HID Mouse / Keyboard** appears in Windows Device Manager.

## C. First complete-system test

1. Power on the Controller (`Gravix_Zyro_Controller.ino`) and confirm LCD & OLED show `Radio: OK`, `IMU: OK`, `Touch: READY`.
2. Plug in the Receiver (`Gravix_Zyro_Receiver.ino`) and confirm Serial Monitor shows `RX=...` packets incrementing.
3. Test touchpad movement and tap-to-click.
4. Test joystick simultaneous cursor movement.
5. Test `BTN_LEFT` (GPIO13), `BTN_RIGHT` (GPIO14), and `BTN_BACK` (GPIO26).
