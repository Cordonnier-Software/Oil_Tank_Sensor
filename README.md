# Oil Tank Sensor

An [ESPHome](https://esphome.io/) firmware for an ESP32 that measures the oil level in a
home heating-oil tank with a laser time-of-flight sensor and reports it to
[Home Assistant](https://www.home-assistant.io/) (or to its own built-in web page).

It converts the measured distance into **gallons**, **percent full**, **estimated days
remaining**, a **low-oil alert**, and a plain-English **status**.

![Wiring diagram](wiring-diagram.png)

*(Vector version: [`wiring-diagram.svg`](wiring-diagram.svg))*

## Hardware

| Part | Notes |
|---|---|
| ESP32 dev board | Built and tested on an ESP-WROOM-32 board (`esp32dev`), USB-C |
| TOF400C module | VL53L1X laser ToF sensor, I2C, 3.3 V/5 V, up to ~4 m |
| 4 jumper wires + 1 for XSHUT | Dupont wires are fine for the bench |
| Mounting | A 4" pipe fitting on top of the tank with the sensor facing straight down |

The firmware is set up for a **275-gallon obround tank, 27" W x 44" H x 60" L**, with the
sensor face 3" above the tank top. If your tank differs, see [Customising](#customising).

## Wiring

Power off while wiring, and wire by pin label, not wire colour.

| TOF400C pin | ESP32 pin | Notes |
|---|---|---|
| VIN | 3V3 | Use 3.3 V so the I2C lines stay at 3.3 V logic |
| GND | GND | |
| SDA | GPIO21 | |
| SCL | GPIO22 | |
| XSHUT | 3V3 | Must be high. If it floats or is low, the chip stays in reset and is not found |
| INT | not connected | Unused by this firmware |

**Solder the header pins to the module.** Unsoldered pins give intermittent or no I2C
detection (`Found no devices` / `Boot timeout` in the log).

## Setup

1. Install ESPHome (`pipx install esphome` or `uv tool install esphome`).
2. Create `secrets.yaml` next to `oil-tank-sensor.yaml` (it is git-ignored):

   ```yaml
   wifi_ssid: "YourNetwork"
   wifi_password: "YourPassword"
   oil_api_encryption_key: "<32-byte base64 key>"   # esphome can generate one
   oil_ota_password: "choose-a-password"
   ```

   Generate an API key with `openssl rand -base64 32`.
3. **Change the fallback hotspot password** in `oil-tank-sensor.yaml`
   (`wifi: ap: password:`). The default is public.
4. Connect the ESP32 by USB and flash:

   ```bash
   esphome run oil-tank-sensor.yaml --device /dev/ttyUSB0
   ```

   Later updates can go over WiFi: `esphome run oil-tank-sensor.yaml`.
5. In Home Assistant, the device is discovered automatically under
   **Settings > Devices & Services > ESPHome**. You can also open
   `http://oil-tank-sensor.local` for the built-in web page.

## First power-up checks

1. The ESPHome log shows `Found device at address 0x29`.
2. Move a card toward the lens. The distance must track smoothly down to a few inches.
3. The sensor updates every 30 minutes by default. Use the **Update Oil Level** button to
   force a reading.
4. Compare the reported gallons or percent with the physical gauge, then calibrate the
   offset (below).

## Entities

| Entity | Description |
|---|---|
| Oil Level Distance | Corrected distance in inches (3" = full, 47" = empty) |
| Oil Level Gallons | Gallons from an obround cross-section model |
| Oil Level Percent | Percent of 275 gal |
| Oil Days Remaining | Gallons divided by assumed daily usage |
| Oil Level Low | On when under 50 gallons |
| Oil Status | `Good`, `Moderate`, `Low - Schedule Delivery`, `CRITICAL - Order Now!` |
| Update Oil Level | Button: take a reading now |
| WiFi Signal, IP Address | Diagnostics |

## Calibrating the offset

The `offset` filter ships at **0.0**, a baseline you tune for your install. The sensor
measures from its own window, and your mounting changes the reference point.

1. Mount the sensor in its final position.
2. Measure the oil with a stick or gauge and work out the true distance from the sensor face.
3. Compare it with the reported **Oil Level Distance**, then set
   `offset = true distance - reported distance` in the `filters:` block and reflash.
4. Check again at a second oil level.

## Customising

All the tank settings are in `oil-tank-sensor.yaml`:

- **Tank size:** `tank_width`, `tank_height`, `tank_length`, `tank_capacity` in the
  *Oil Level Gallons* lambda, plus the `47.0f` (sensor-to-tank-bottom distance), and the
  3"-47" limits in the distance sensor's `lambda` filter.
- **Daily usage:** `daily_usage` in the *Oil Days Remaining* lambda (default 3 gal/day).
- **Low-oil threshold:** `gallons < 50` in the *Oil Level Low* binary sensor.
- **Update interval:** `update_interval` on the distance sensor (default `30min`).

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Found no devices` / `Boot timeout` | Unsoldered header, XSHUT not at 3V3, bad jumper, or no power |
| Distance stuck at 3.0" | The corrected reading is 3" or less and the limit hides it. Check the target and mounting |
| Values show as unknown, log has `Range status` | The reading failed, often from a weak return. Check the lens and aim |
| Readings 1-2" short on a bench target | Glossy surface (e.g. a phone screen) scatters the beam. Use a flat matte target |
| WiFi `Handshake Failed` / `Auth Expired` | Wrong password, weak signal, or marginal USB power. Try `power_save_mode: none` under `wifi:` |
| No readings at all | Target out of range (about 4 m max) or pointing at open air |

Oil is a glossy surface. Aim the sensor straight down, keep the beam clear of the pipe
walls, and check readings against a gauge at several levels.

## History

- Originally an ultrasonic design (JSN-SR04T, then A02YYUW). The beam angle picked up false
  reflections inside the tank, so it moved to a laser ToF sensor.
- The old +29.5" offset belonged to the JSN-SR04T and does not apply to this sensor.

## Acknowledgements

Thanks to the [ESPHome](https://esphome.io/) team and community for the framework and the
`vl53l1x` sensor component this project is built on, and to the
[Home Assistant](https://www.home-assistant.io/) project.

## License

[MIT](LICENSE)
