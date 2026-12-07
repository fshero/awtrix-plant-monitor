# AWTRIX NG – Plant Monitor (Ulanzi TC002)

![AWTRIX NG](https://img.shields.io/badge/AWTRIX-NG-blue?style=flat-square)
![Display](https://img.shields.io/badge/Ulanzi%20TC002-52x16-brightgreen?style=flat-square)
![Language](https://img.shields.io/badge/Berry-Script-purple?style=flat-square)
![Protocol](https://img.shields.io/badge/MQTT-JSON%20%2F%20Number-orange?style=flat-square)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Ready-41BDF5?style=flat-square&logo=homeassistant&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.1-informational?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

An animated **AWTRIX NG Berry app** designed for the **Ulanzi TC002 (52×16)** that monitors houseplant soil moisture via MQTT and brings your plant's health to life with smooth pixel-art animations.

---

## Preview

### Health States (Monstera)

| Thriving | Okay | Thirsty |
| :---: | :---: | :---: |
| ![Monstera Thriving](img/awtrix-20261207121428.gif) | ![Monstera Okay](img/awtrix-20261207121449.gif) | ![Monstera Thirsty](img/awtrix-20261207121532.gif) |

### More Plant Profiles

| Cactus (Thriving) | Fern (Thriving) |
| :---: | :---: |
| ![Cactus Thriving](img/awtrix-20261207121555.gif) | ![Fern Thriving](img/awtrix-20261207121643.gif) |

| Snake Plant (Thriving) | Snake Plant (Thirsty) |
| :---: | :---: |
| ![Snake Plant Thriving](img/awtrix-20261207121611.gif) | ![Snake Plant Thirsty](img/awtrix-20261207121624.gif) |

| Orchid (Thriving) | Orchid (Thirsty) |
| :---: | :---: |
| ![Orchid Thriving](img/awtrix-20261207121659.gif) | ![Orchid Thirsty](img/awtrix-20261207121712.gif) |

---

## Features

- **Six Distinct Animated Plant Profiles** (selectable right in the app settings):
  - **Monstera:** Iconic fenestrated tropical leaves with a gentle organic sway, rising vitality sparkles when thriving, and drooping fronds with a falling water drop cue when thirsty.
  - **Ficus:** Woody trunk with a lush, softly rustling tree canopy, rippling sunlit highlights, and a gently drifting dry leaf + water drop cue when it needs water.
  - **Cactus:** Ribbed desert saguaro with curved side arms and a blooming pink-and-gold crown flower when thriving.
  - **Snake Plant:** Tall, upright variegated sword blades with golden edges, subtle staggered sway, and a rising emerald light sheen.
  - **Fern:** Cascading feathery fronds rippling softly in a breeze, drooping over the pot rim when dry.
  - **Orchid:** Glossy basal leaves with a graceful arching flower spike and luminous magenta-gold blossoms that shimmer when hydrated and bow when thirsty.
- **Smooth Health-Reactive Visuals:** Foliage color (vibrant emerald → warm olive → dry yellow-olive), soil tone inside the terracotta pot, leaf posture, and sway rhythm adapt continuously to soil moisture.
- **Clean 52×16 Telemetry Layout:**
  - Plant name (automatically bounces softly if a longer custom name is set)
  - Animated droplet icon + color-coded soil moisture percentage
  - Optional colored moisture bar with a subtle moving sheen and a visible marker at your configured watering threshold
- **Optional "Only When Thirsty" Mode:** Automatically skips the app in the AWTRIX rotation while your plant is hydrated and only shows it once moisture drops below the watering threshold.
- **Multi-Plant Ready:** Install the same script under multiple names (e.g. `plant_monstera`, `plant_ficus`) to monitor several plants in your rotation, each with its own settings.
- **Zero-Allocation Render Loop:** Silky-smooth ~40 FPS driven by `now_ms()` with zero heap allocations inside `draw()`.
- **Flexible MQTT Input:** Parses JSON payloads (`{"moisture": 64.5, "temperature": 20.2}`) as well as plain numeric payloads (`64.5`).

---

## Requirements

- **Ulanzi TC002** (52×16 LED matrix) running **AWTRIX NG**
- Configured **MQTT broker** in AWTRIX NG
- Soil moisture sensors (e.g., via **Home Assistant**, Zigbee2MQTT, or ESPHome)

---

## Installation on AWTRIX NG

1. Open your AWTRIX NG web interface (device IP or `http://awtrixng-xxxxxx.local`).
2. Go to the **Scripts** tab and create a new script named `plant_monitor`.
3. Paste the full contents of [`plant_monitor.ax`](./plant_monitor.ax) and click **Save**.
4. Configure your plant on the **Apps** tab by clicking the **gear icon** next to `Plant Monitor`.

---

## Settings (`@config`)

All options are exposed in the AWTRIX web UI (**Apps → gear icon**) — no code edits required:

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **Plant** (`plant`) | Select | `monstera` | Selects the plant species, pixel art, and animation (`monstera`, `ficus`, `cactus`, `snake`, `fern`, `orchid`). |
| **Display Name** (`label`) | Text | *(empty)* | Custom display name (leave empty to use the default plant name). |
| **MQTT Topic** (`topic`) | Text | `awtrix/plants/{plant}` | MQTT topic. `{plant}` is automatically replaced with the selected plant. |
| **Water Threshold** (`min_moist`) | Slider | `30 %` | Below this value, the plant signals it needs water. |
| **Optimal From** (`ok_moist`) | Slider | `55 %` | Above this value, the plant looks lush with vitality sparkles. |
| **Moisture Bar** (`show_bar`) | Switch | `on` | Displays a colored moisture bar with a watering threshold marker along the bottom. |
| **Only When Thirsty** (`only_dry`) | Switch | `off` | Skips the app in the rotation unless soil moisture is below the watering threshold. |

---

## MQTT Payload Format

By default, the script subscribes to `awtrix/plants/{plant}`, which resolves to:
- `awtrix/plants/monstera`
- `awtrix/plants/ficus`
- `awtrix/plants/cactus`
- `awtrix/plants/snake`
- `awtrix/plants/fern`
- `awtrix/plants/orchid`

Expected JSON payload (ideally published with `retain: true`):

```json
{
  "plant": "monstera",
  "moisture": 64.5,
  "temperature": 20.2
}
```

> **Note:** `temperature` is included in the payload for future extensions; currently only `moisture` is displayed. Plain numeric payloads (e.g., `64.5`) are also supported automatically.

---

## Home Assistant Automation

See [`homeassistant/plant_monitor_mqtt_automation.yaml`](./homeassistant/plant_monitor_mqtt_automation.yaml) for a ready-to-use Home Assistant automation that publishes both soil moisture and temperature as retained JSON messages on sensor updates, Home Assistant startup, and every 15 minutes.

Simply adjust the sensor entity IDs to match your own Home Assistant setup.

---

## License

MIT / Community Script for AWTRIX NG.
