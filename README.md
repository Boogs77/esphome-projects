# ESPHome projects

Home automation devices built around ESP8266 and ESP32 modules running
[ESPHome](https://esphome.io/), used with Home Assistant. Each project has its own repository; this
page is the index.

| | Project | What it does | Hardware | State |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Boogs77/gate-wifi/main/v2/images/3d_front.png" width="180"> | [**gate-wifi**](https://github.com/Boogs77/gate-wifi) | opens a gate through its control unit, reads its status and the temperature | ESP-12E, own PCB | 2021 board in use; rev. 02 not built |
| <img src="https://raw.githubusercontent.com/Boogs77/rgbw-lamp/main/images/inside_lamp.jpg" width="180"> | [**rgbw-lamp**](https://github.com/Boogs77/rgbw-lamp) | RGBW ceiling lamp that keeps its wall switch | ESP-12F, perfboard or PCB | 2021 lamps in use; rev. 02 not built |
| <img src="https://raw.githubusercontent.com/Boogs77/rfid-alarm/main/docs/wiring.png" width="180"> | [**rfid-alarm**](https://github.com/Boogs77/rfid-alarm) | tag reader and armed/disarmed LEDs for the house alarm | NodeMCU, MFRC522 | in use |
| <img src="https://raw.githubusercontent.com/Boogs77/donkey-kong-cabinet/main/docs/wiring.png" width="180"> | [**donkey-kong-cabinet**](https://github.com/Boogs77/donkey-kong-cabinet) | tells Home Assistant the running game of an arcade cabinet and shows its artwork | NodeMCU, USB to the cabinet PC | in use |
| <img src="https://raw.githubusercontent.com/Boogs77/veranda-sensor/main/docs/wiring.png" width="180"> | [**veranda-sensor**](https://github.com/Boogs77/veranda-sensor) | temperature, humidity and motion in the veranda | NodeMCU, DHT22, HC-SR501 | in use |
| <img src="https://raw.githubusercontent.com/Boogs77/garden-irrigation/main/docs/wiring.png" width="180"> | [**garden-irrigation**](https://github.com/Boogs77/garden-irrigation) | six-zone garden irrigation with a safety timer on every zone | NodeMCU, 6-relay board, 12 V valves | in use |
| <img src="https://raw.githubusercontent.com/Boogs77/moon-patrol-cabinet/main/docs/wiring.svg" width="180"> | [**moon-patrol-cabinet**](https://github.com/Boogs77/moon-patrol-cabinet) | turns an arcade cabinet on and off and shows the artwork of the running game | NodeMCU and a relay board | clean redesign, not tested |
| <img src="https://raw.githubusercontent.com/Boogs77/esp32-house-synoptic/main/images/synoptic_front.png" width="180"> | [**esp32-house-synoptic**](https://github.com/Boogs77/esp32-house-synoptic) | floor plan of the house with a LED for each door, window and motion sensor | ESP32, own PCB, 3D printed case | design stage, not built |
| <img src="https://raw.githubusercontent.com/Boogs77/esp-rs485-growattsph/main/images/board.jpg" width="180"> | [**esp-rs485-growattsph**](https://github.com/Boogs77/esp-rs485-growattsph) | reads a Growatt SPH solar inverter over RS485 | ESP32-WROOM, RS485 converter, mains module | built and tested: values match the Growatt datalogger (test period until end of January 2027) |

## Common choices

- **No secrets in the repositories.** WiFi names and passwords go in a local `secrets.yaml`; the
  newer projects include an example file to copy.
- **Home Assistant native API**, updates over WiFi.
- **Dark web page.** `gate-wifi` and `rgbw-lamp` load a small `dark.js` that gives the ESPHome web
  server a dark theme
  ([source](https://github.com/Boogs77/rgbw-lamp/blob/main/v2/esphome/dark.js), MIT).

Each repository has its own license.
