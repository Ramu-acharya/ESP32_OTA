# ESP32_OTA

Over-the-air (OTA) firmware updates for the ESP32 using the Arduino IDE and `ArduinoOTA`.

## Example

[`Sample_OTA_same_network`](ESP32_OTA/Sample_OTA_same_network) connects to Wi-Fi, accepts OTA uploads from a computer on the same network and blinks the built-in LED. The [step-by-step guide](ESP32_OTA/Sample_OTA_same_network/README.md) has screenshots.

## Quick start

1. Install the ESP32 board package in the Arduino IDE.
2. Open `Sample_OTA_same_network.ino` and enter your Wi-Fi name and password.
3. Upload once over USB.
4. Open the serial monitor at 115200 baud and note the IP address.
5. Select the network port with that address and upload again, wirelessly.

## Security

The sample sets no OTA password, so anyone on the same network can upload firmware. Before using it outside a test bench, add this before `ArduinoOTA.begin()`:

```cpp
ArduinoOTA.setPassword("choose-a-strong-password");
```

Do not commit real Wi-Fi or OTA passwords.

## Licence

[MIT](LICENSE)
