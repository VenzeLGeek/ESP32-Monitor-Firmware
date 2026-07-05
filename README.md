# ESP32 Monitor — Firmware

The ESP32 firmware for my energy-efficient wireless sensor network (B.Sc. thesis, Technical University of Košice, Slovakia, 2026).

Written in **C++** (Arduino framework), it turns an ESP32 board into a battery-powered node that measures soil moisture, temperature and air humidity and streams the data over Bluetooth Low Energy.

## Highlights

- **Three switchable power modes** — Normal, Light Sleep, Deep Sleep — changed at runtime with **no reflashing and no hardware change**, cutting current draw by up to ~93% in Deep Sleep.
- **Two BLE modes** via **NimBLE**: GATT (direct, live link) and a connectionless **Broadcast** mode I built for Deep Sleep — so data is still visible while the board sleeps.
- **Crash-safe logging** to on-board flash (**LittleFS**) with **auto-resume** across power loss via **NVS**.
- **Wi-Fi / SMTPS email alerts** when a reading crosses a threshold.
- Sensors: **SHT35** (I²C, temperature/humidity) + a capacitive soil-moisture sensor (12-bit ADC).

## Files

```
ESP32_DevKit_v3_3_9_II.ino          — build for the ESP32 DevKitC V4
ESP32_Universal_Node_v3_3_9_II.ino  — build for the Universal Node
```

## Flashing (Arduino IDE)

1. Install the ESP32 board package (Boards Manager → "esp32").
2. Add the libraries: NimBLE-Arduino, Sensirion Gadget BLE, SensirionI2cSht3x, Sensirion UPT Core.
3. Open the `.ino`, select **ESP32 Dev Module** + the right port, and click **Upload**.

The desktop app that talks to this firmware lives in a separate repo: **ESP32-Monitor-App**.

## License

© 2026 Yan Kasabutski. All rights reserved — published for portfolio purposes. See `LICENSE.txt`.

**Author:** Yan Kasabutski · yan6050773@gmail.com
