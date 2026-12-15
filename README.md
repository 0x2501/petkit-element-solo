# PetKit Fresh Element Solo - ESPHome Configuration

## Overview

The [**PetKit Fresh Element Solo**][petkit-solo] is an automatic pet feeder for
cats and small-to-medium dogs that normally relies on a proprietary cloud app.
Its mainboard uses an **ESP32-WROOM-32D** microcontroller, allowing it to be
flashed with [ESPHome][esphome] for 100% local, offline-first control with Home
Assistant.

The feeder is powered by any **5 V DC** barrel power supply and supports
**5xAAA batteries** as emergency backup power.

---

## Features

- **Offline-first scheduled feeding:** Stores up to **16 daily feeding
  schedules** in NVS flash (`schedule_storage`). Both Wi-Fi and API
  `reboot_timeout` are set to `0s`, and the onboard RTC keeps time across
  reboots or Home Assistant outages (automatically synced whenever HA
  connects).
- **Dispenser Schedule Card support:** Drop-in compatible with [Dispenser
  Schedule Card][schedule-card] for managing schedules directly from your Home
  Assistant dashboard.
- **Jam detection & automatic unjamming:** Tracks each scoop via the motor
  hall-effect sensor. If a scoop doesn't complete within
  `MOTOR_PROTECTION_TIMEOUT` (`10s`), the feeder automatically reverses the
  motor briefly and retries up to `UNJAM_ATTEMPTS` (`2`) times before halting,
  sounding the alarm, and firing an HA event.
- **Hardware-counted food chute sensor:** Uses `pulse_counter` on `GPIO14` so
  fast kibble pulses aren't missed. Compares pulses-per-scoop against a
  configurable `Low food threshold` and alerts hourly (7 AM - 10 PM) if the
  hopper is low or empty.
- **Smart physical button:** Pressing the side button clears an active
  `"Food level is low"` alert; otherwise it triggers a manual dispense using
  the configured `Manual Dispense Amount`. On battery power (or waking from
  deep sleep), a **short press** feeds normally, while a **1 s long press**
  polls `GPIO21` to check DC power without dispensing—disabling deep sleep and
  playing `POWER_SOUND` if DC is back, or keeping deep sleep and playing
  `LOW_BATTERY_SOUND` if still on battery.
- **Power & battery monitoring:** Detects AC/DC vs. battery power, measures DC
  input voltage and battery pack voltage, and estimates battery percentage for
  5xAAA **NiMH**, **Alkaline**, or **Lithium (Li-FeS2)** packs—or **`None`**
  for AC-only setups.
- **Battery-saving deep sleep:** After `5min` on battery power (`GPIO21` HIGH),
  enters ESP32 deep sleep to conserve the 5xAAA backup pack. Wakes quietly
  (no startup chime or blinking LED) for scheduled feedings, immediately on a
  physical button press (`GPIO34`), or every `10 min` to check Wi-Fi/Home
  Assistant (waiting up to `20s` for Wi-Fi, then refreshing sensors, firing
  `esphome.feeder_battery_checkin`, syncing the RTC, and staying awake `10s`
  after HA connects). Automatically stays awake once DC power (`GPIO21` LOW)
  is detected on wake, and never sleeps during a dispense or OTA update.
- **Automatic battery detection:** If `Battery Type` is set to `"None"` and
  batteries are later installed, the firmware automatically switches
  `Battery Type` to `"Alkaline"`, enables voltage/percentage reporting, and
  fires an HA event reminding you to confirm the chemistry.
- **First-time setup wizard:** Uses ESPHome's `api.wizard` to prompt for your
  battery chemistry when adding the device to Home Assistant.
- **Audio & LED feedback:** RTTTL buzzer tunes for startup, feed, alert clear,
  and jam/low-food sirens (with a `Mute sounds` switch that still allows
  critical low-food alarms), plus status LED states (fast blink when
  disconnected, solid when connected, slow glow while dispensing).
- **Boot log replay:** ESPHome's `logger.replay_boot_logs` is enabled to replay
  boot logs to the serial console for debugging after firmware updates; only
  seen by `esphome logs`.

---

## Setup & Flashing

### Prerequisites

- **ESPHome 2026.11+** (required for `api.wizard` and
  `logger.replay_boot_logs`).
- A **3.3 V USB-to-TTL adapter** for the initial serial flash (subsequent
  updates work over Wi-Fi OTA). For board disassembly and UART pad locations,
  see the [ESPHome Devices guide for the PetKit Fresh Element
  Solo][esphome-device].
- A `secrets.yaml` file in your ESPHome config directory containing:

```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
fresh_element_solo__encryption_key: "your-base64-esphome-api-encryption-key"
```

### 1. Create Your Device Configuration

This repository uses ESPHome [remote Git packages][esphome-packages]: your
device YAML only needs your personal `substitutions`, `api`, and `wifi`
settings, while ESPHome automatically pulls the core firmware from
[`packages/petkit-element-solo.yaml`](packages/petkit-element-solo.yaml).

Secrets like Wi-Fi credentials should be stored in a `secrets.yaml` file
in your ESPHome config directory, or be handled by ESPHome Builder. You can easily generate a new encryption key by accessing [ESPHome API Documentation](https://esphome.io/components/api/#configuration-variables), or by using the ESPHome API Component in ESPHome Builder.

Copy [`petkit-element-solo.yaml`](petkit-element-solo.yaml) into your ESPHome
config directory (or paste the configuration below into a new device in the
ESPHome Dashboard):

```yaml
substitutions:
  name: fresh-element-solo
  friendly_name: "Petkit Fresh Element Solo"
  device_description: "Petkit Fresh Element Solo Pet Feeder"
  log_level: INFO

  CONFIG_TIMEZONE: "America/Los_Angeles"
  CONFIG_DISPENSE_UOM: "scoops"
  CONFIG_DISPENSE_MIN_AMOUNT: "1"
  CONFIG_DISPENSE_MAX_AMOUNT: "6"
  CONFIG_DISPENSE_AMOUNT_STEP: "1"

packages:
  petkit_element_solo:
    url: https://github.com/0x2501/petkit-element-solo
    ref: main
    files: [packages/petkit-element-solo.yaml]
    refresh: 1d

api:
  encryption:
    key: !secret fresh_element_solo__encryption_key

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  # Optional: set a static IP or mDNS hostname for OTA/logs
  # use_address: 192.168.x.x
```

> [!TIP]
> For production stability, you can pin `ref:` to a specific Git tag or commit
> hash instead of `main`. To force ESPHome to check for upstream updates on
> every compile, set `refresh: 0s`. For local development inside a clone of
> this repo, replace the remote `packages:` entry with
> `petkit_element_solo: !include packages/petkit-element-solo.yaml`.

### 2. Customize Substitutions

Any substitution defined in your device YAML overrides the defaults in
[`packages/petkit-element-solo.yaml`](packages/petkit-element-solo.yaml):

| Substitution | Default | Description |
| :--- | :--- | :--- |
| `name` | `fresh-element-solo` | ESPHome device hostname / entity prefix |
| `friendly_name` | `"Petkit Fresh Element Solo"` | Display name in Home Assistant |
| `device_description` | `"Petkit Fresh Element Solo Pet Feeder"` | ESPHome device comment / description |
| `log_level` | `INFO` | Set to `DEBUG` for verbose logging |
| `CONFIG_TIMEZONE` | `"America/Los_Angeles"` | IANA timezone for scheduled feedings |
| `CONFIG_DISPENSE_UOM` | `"scoops"` | Unit shown in HA and the schedule card |
| `CONFIG_DISPENSE_MIN_AMOUNT` | `"1"` | Minimum scoops per feeding |
| `CONFIG_DISPENSE_MAX_AMOUNT` | `"6"` | Maximum scoops per feeding |
| `CONFIG_DISPENSE_AMOUNT_STEP` | `"1"` | Step size for the dispense amount slider |
| `MOTOR_PROTECTION_TIMEOUT` | `"10s"` | Optional override: seconds per scoop before unjam |
| `UNJAM_ATTEMPTS` | `"2"` | Optional override: reverse-unjam retries before jam |
| `STARTUP_SOUND` / `ERROR_SOUND` / `FEED_SOUND` / `CLEAR_SOUND` / `POWER_SOUND` / `LOW_BATTERY_SOUND` | RTTTL strings | Optional overrides: customizable buzzer melodies |
| `BATTERY_SLEEP_GRACE_PERIOD` | `"5min"` | Optional override: delay after losing DC power before entering deep sleep |
| `BATTERY_CHECKIN_INTERVAL` | `"600"` | Optional override: max seconds between periodic Wi-Fi/HA battery wakes |
| `BATTERY_WIFI_TIMEOUT` | `"20s"` | Optional override: max time to wait for Wi-Fi on a deep-sleep wake |
| `BATTERY_HA_CHECKIN_DURATION` | `"10s"` | Optional override: time to stay connected to HA after check-in before sleeping |
| `BATTERY_SCHEDULE_WAKE_LEAD` | `"15"` | Optional override: seconds before a scheduled feeding to wake from deep sleep |
| `BATTERY_BUTTON_LONG_PRESS_TIME` | `"1s"` | Optional override: hold duration on battery to check DC power instead of feeding |

### 3. Flash & Run the Setup Wizard

1. Flash your `petkit-element-solo.yaml` to the device.
2. When Home Assistant discovers the device, add it using your API encryption
   key.
3. The **Battery Chemistry** setup wizard will prompt you to select `None`,
   `NiMH`, `Alkaline`, or `Lithium`. You can change this at any time later via
   the **Battery Type** config entity.

---

## Home Assistant Integration

### Exposed Entities

| Entity | Domain | Category | Description |
| :--- | :--- | :--- | :--- |
| **Dispense food** | `button` | Primary | Manually dispense `Manual Dispense Amount` scoops |
| **Clear status** | `button` | Primary | Clears `"Food level is low"` and resets last dispense counters |
| **Manual Dispense Amount** | `number` | Primary | Scoops dispensed by the dashboard or physical button (`1-6`) |
| **Mute sounds** | `switch` | Primary | Mutes non-critical buzzer sounds (low-food sirens still sound) |
| **Dispensed Today** | `sensor` | Primary | Total scoops dispensed since midnight |
| **Schedule** | `text_sensor` | Primary | Serialized schedule string consumed by `dispenser-schedule-card` |
| **AC Power** | `binary_sensor` | Primary | `On` when powered by `5 V DC`, `Off` when running on batteries |
| **Signal** | `sensor` | Primary | Wi-Fi RSSI (dBm) |
| **Low food threshold** | `number` | Config | Minimum chute optical pulses per scoop before alerting (`1-10`) |
| **Battery Type** | `select` | Config | `None`, `NiMH`, `Alkaline`, or `Lithium` |
| **State** | `text_sensor` | Diagnostic | Current feeder state (`Waiting to dispense`, `Dispensing`, `Food dispensed`, `Unjamming`, `Jam / motor timeout`, `Food level is low`, `Normal`) |
| **Reboot Reason** | `text_sensor` | Diagnostic | Last ESP32 reset reason |
| **Dispensed food quantity** | `sensor` | Diagnostic | Chute optical pulse count from the last dispense |
| **Dispensed food scoops** | `sensor` | Diagnostic | Scoop count from the last dispense |
| **DC Voltage** | `sensor` | Diagnostic | Measured `5 V DC` input voltage (`0.00 V` when unplugged) |
| **Battery Voltage** | `sensor` | Diagnostic | Measured `5xAAA` pack voltage (`Unknown` when `Battery Type` is `None`) |
| **Battery Level** | `sensor` | Diagnostic | Estimated battery % (`Unknown` when `Battery Type` is `None`) |
| **Restart** | `button` | Diagnostic | Reboots the ESP32 (disabled by default) |

### Exposed API Actions

These will be used by [Dispenser Schedule Card](#dashboard-schedule-card):

- `esphome.fresh_element_solo_dispense` (`amount: int`) — Dispense a specific
  number of scoops.
- `esphome.fresh_element_solo_set_scheduled_dispense` (`id`, `hour`, `minute`,
  `amount`) — Add or update a schedule slot (`0` to `MAX_ENTRIES - 1`).
- `esphome.fresh_element_solo_remove_scheduled_dispense` (`id`) — Delete a
  schedule slot.

#### Dashboard Schedule Card

Install [`Dispenser Schedule Card`][schedule-card] via HACS and add a card to
your dashboard (adjust `entity` and `conversion_factor` to match your entity ID
and kibble weight):

```yaml
type: custom:dispenser-schedule-card
device:
  type: custom
  entity: sensor.petkit_fresh_element_solo_schedule
  actions:
    add: esphome.fresh_element_solo_set_scheduled_dispense
    edit: esphome.fresh_element_solo_set_scheduled_dispense
    remove: esphome.fresh_element_solo_remove_scheduled_dispense
  max_entries: 16
  min_amount: 1
  max_amount: 6
  step_amount: 1
  status_map:
    - 0 -> dispensed
    - 1 -> failed
    - 254 -> dispensing
    - 255 -> pending
  status_pattern: (?<id>[0-9]{1,2}),(?<hour>[0-9]{1,2}),(?<minute>[0-9]{1,2}),(?<amount>[0-9]{1,2}),(?<status>[0-9]{1,3}),?
unit_of_measurement:
  one: scoop
  other: scoops
alternate_unit:
  unit_of_measurement: g
  conversion_factor: 8  # grams per scoop; weigh a few dispenses to calibrate
  approximate: true
display:
  dispensed:
    icon: mdi:check-bold
  failed:
    color: var(--error-color)
    icon: mdi:clock-alert-outline
  dispensing:
    icon: mdi:clock-check-outline
  pending:
    icon: mdi:clock-outline
```

### Custom Home Assistant Events

| Event | Payload Fields | Trigger |
| :--- | :--- | :--- |
| `esphome.feeder_food_dispensed` | `message`, `scoops` | Dispense completed successfully |
| `esphome.feeder_jam` | `device`, `scoops_served`, `scoops_requested`, `message` | Motor timed out after all unjam attempts |
| `esphome.feeder_food_low` | `message`, `level` (`warning` / `critical`) | Pulses/scoop fell below `Low food threshold` (`critical` if 0 pulses) |
| `esphome.feeder_battery_detected` | `device`, `voltage`, `message` | Batteries (`> 5.0 V`) detected while `Battery Type` was `None` |
| `esphome.feeder_battery_checkin` | `device`, `wakeup_cause`, `battery_voltage`, `battery_level`, `message` | Feeder woke from battery deep sleep and connected to Home Assistant |

#### Sample Notification Automation

```yaml
alias: Pet Feeder Alerts
triggers:
  - trigger: event
    event_type:
      - esphome.feeder_jam
      - esphome.feeder_food_low
      - esphome.feeder_battery_detected
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: Pet Feeder Alert
      message: "{{ trigger.event.data.message }}"
```

---

## GPIO Pinout

| Pin | Direction / Bus | Function | Notes |
| :--- | :--- | :--- | :--- |
| `GPIO1` | UART TX | Serial TX | Disabled |
| `GPIO3` | UART RX | Serial RX | Disabled |
| `GPIO4` | I2C SCL | PCF8563 RTC clock | Address `0x51` |
| `GPIO5` | Output (LEDC) | Status LED | Strapping pin (`ignore_strapping_warning: true`) |
| `GPIO14` | Input (PCNT) | Food optical sensor | Hardware `pulse_counter`, rising-edge increment |
| `GPIO15` | I2C SDA | PCF8563 RTC data | Strapping pin (`ignore_strapping_warning: true`) |
| `GPIO16` | Output (LEDC) | RTTTL buzzer | Audio feedback & alarms |
| `GPIO17` | Output | Motor reverse | Interlocked with `GPIO18` (`300ms` dead time) |
| `GPIO18` | Output | Motor forward | Interlocked with `GPIO17` (`300ms` dead time) |
| `GPIO19` | Output | Feeder motor power enable | Must be active for forward/reverse motor drive |
| `GPIO21` | Input | AC/DC power detect | `LOW` = DC power present, `HIGH` = on battery (`inverted: true`) |
| `GPIO27` | Input | Motor rotation sensor | Hall-effect/optical slit (`inverted: true`, `30ms` debounce) |
| `GPIO33` | Output | Feeder sensors power enable | Powers optical/motor sensors during dispense |
| `GPIO34` | Input | Manual feed button | Physical button (`inverted: true`, input-only) |
| `GPIO36` | Input (ADC1) | Battery voltage | ~3.099x voltage divider, `attenuation: auto` |
| `GPIO39` | Input (ADC1) | DC input voltage | ~3.118x voltage divider, `attenuation: auto` |

---

## Power & Hardware Notes

> [!WARNING]
> **Never apply 5 V to the ESP32's 3.3 V rail or GPIO pins** when flashing over
> UART. Always use a **3.3 V** USB-to-TTL serial adapter and disconnect the
> feeder's 5 V power supply and batteries while flashing.

- **Power-loss reboot behavior:** Unplugging the 5 V DC barrel jack causes the
  ESP32 to briefly reboot as it switches over to battery backup (restoring DC
  power does *not* reboot it). Because schedules are stored in NVS flash and
  time is restored from the PCF8563 RTC on boot, scheduled feedings continue
  reliably after a power outage.
- **Deep sleep & `GPIO21` hardware constraint:** On the ESP32-WROOM-32D,
  `GPIO21` (`DC Power`) is not an RTC GPIO and cannot directly wake the chip
  from deep sleep. Instead, `GPIO34` (`Manual Feed Button`, `RTC_GPIO4`) provides
  instant `ext0` hardware wake, while DC power restoration (`GPIO21` returning
  LOW) is detected automatically on the next periodic 10-minute wake or
  scheduled feeding wake—or immediately by **holding the physical button for
  1 s** (plays `POWER_SOUND` and resumes always-on operation if DC is back, or
  plays `LOW_BATTERY_SOUND` and stays in battery deep-sleep mode if not).
- **ADC calibration & floor clamping:** Both `GPIO36` (x3.099) and `GPIO39`
  (x3.118) clamp readings below `0.1 V` to `0.00 V` to suppress the ESP32 ADC's
  `~0.075 V` zero-volt floor. To calibrate these to your specific hardware,
  measure the voltages at each pin using a multimeter (with 5 V DC power
  plugged in and batteries removed) and adjust the calibration values in
  [`packages/petkit-element-solo.yaml`](packages/petkit-element-solo.yaml)
  accordingly.
- **5xAAA battery discharge curves:**
  - **NiMH (1.2 V nominal):** `5.00 V` (0%) → `6.65 V` (100%)
  - **Alkaline (1.5 V):** `5.00 V` (0%) → `7.75 V` (100%)
  - **Lithium / Li-FeS2 (1.5 V):** `5.50 V` (0%) → `8.25 V` (100%)
    - Very flat mid-discharge plateau; treat `< 15-20%` as ready to replace.

## Credits and Sources

- [ESPHome device page][esphome-device-page]
- [Reddit thread][reddit-thread]
- [Dispenser Schedule Card blueprint][schedule-blueprint]

## Disclaimer

You do this at your own risk. Opening and flashing the feeder voids the
warranty and can damage it. Petkit is a trademark of its owner; this project is
not affiliated with Petkit or ESPHome.

### Artificial Intelligence Disclosure Statement:
- **Artificial Intelligence Tool**: Google Gemini Neon High, used Oct-Dec
  2026.
- **Methodology**: AI was given access to ESPHome documentation, previous
  work by n6ham, and discussions in Reddit (see [Credits and Sources](#credits-and-sources)).
- **Data Analysis**: No AI was used during hardware reverse engineering,
  but was used to calculate the battery ADC ratios to match battery and
  DC voltages.
- **Writing—Review & Editing**: This README was prepared by AI to
  summarize how this ESPHome configuration file works.

## License

GPL-3.0

[petkit-solo]: https://www.petkit.com/products/fresh-element-solo
[esphome]: https://esphome.io/
[esphome-packages]: https://esphome.io/components/packages/#remotegit-packages
[schedule-card]: https://github.com/cristianchelu/dispenser-schedule-card
[esphome-device]: https://devices.esphome.io/devices/petkit-fresh-element-solo
[esphome-device-page]: https://devices.esphome.io/devices/petkit-fresh-element-solo-pet-feeder/
[reddit-thread]: https://www.reddit.com/r/Esphome/comments/v19c7p/esphome_on_petkit_solo_feeder/
[schedule-blueprint]: https://github.com/cristianchelu/dispenser-schedule-card/blob/main/docs/dispenser-blueprint.yaml
