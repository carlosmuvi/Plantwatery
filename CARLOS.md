# Carlos build, 6 plants, indoor

Fork of Lumics/Plantwatery, branch `carlos-6plant`.

## What changed from upstream
- Timezone CET to America/Los_Angeles
- Watering time 100 seconds to 10 seconds to start, for indoor pots. Tune up after testing one plant.
- Pump logic inverted for the 5V relay module: LOW = pump on, HIGH = off. Upstream assumed a MOSFET.
- No solar, no battery. USB powered, so battery voltage reading is removed.
- Board is the AITRIP 30-pin ESP32, USB-C, CP2102, not the 38-pin Micro-USB board in the upstream README. Pins used are the same: GPIO 35 sensor, GPIO 4 sensor power, GPIO 33 relay, GPIO 32 unused.

## Wiring per plant, no soldering
- ESP32 GPIO 35 to sensor AOUT
- ESP32 GPIO 4 or 3.3V to sensor VCC, common GND
- ESP32 GPIO 33 to relay IN, relay VCC from 5V/VIN
- Pump through relay screw terminals, powered from the 5V USB supply, not the 3.3V pin
- Tube from pump in the shared bucket inside the cabinet to the pot

## Setup
- Copy `src/config_example.h` to `src/config.h` and fill in WiFi, MQTT, and location. Do not commit `config.h` with real passwords.
- Calibrate the sensor dry vs wet per pot before trusting the threshold.
- Test one plant first.

## Parts
- 6x AITRIP ESP32, bought on Amazon Nov 30, 2026
- AliExpress order 21990501103261130670835708483, $71.25, Nov 30, 2026: 6x 5V relay, sensors 10-pack, pumps 10-pack, Dupont 10/20/30/40cm, blue tube 10m, connectors 1 pack. Delivery Dec 9-14, relay Dec 10-16.
