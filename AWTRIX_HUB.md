# AWTRIX Hub – Copy

Ready-to-paste texts for publishing **Plant Monitor** on the **AWTRIX Hub**.

---

## Short Description

> Animated houseplant moisture monitor: displays soil moisture via MQTT with 6 selectable plants (Monstera, Ficus, Cactus, Snake Plant, Fern, Orchid) and smooth, health-reactive pixel-art animations.

---

## Description

> **Plant Monitor** turns your Ulanzi into a charming, smoothly animated houseplant monitor.
>
> **Highlights:**
> - **6 Selectable Plant Profiles:** Switch directly in the app settings between **Monstera** (fenestrated tropical leaves), **Ficus** (woody trunk & rustling tree crown), **Cactus** (ribbed arms + blooming pink flower when thriving), **Snake Plant** (tall golden-edged sword blades), **Fern** (rippling cascading fronds), and **Orchid** (graceful arching spike with magenta-gold blossoms).
> - **Smooth Health-Reactive Animations:** Foliage color, soil tone, leaf posture, and animation speed adapt smoothly to soil moisture — from thriving emerald greens with soft vitality sparkles to drooping leaves with a falling water drop cue (plus a gently drifting leaf on the Ficus) when it is time to water.
> - **Clean 52×16 Layout:** Plant name, animated droplet badge, color-coded moisture percentage, and an optional moisture bar with a subtle moving sheen and visible watering threshold marker.
> - **Flexible MQTT Support:** Accepts JSON payloads (`{"moisture": 65, "temperature": 20.1}`) as well as plain numeric values. Using `{plant}` in the topic (`awtrix/plants/{plant}`) automatically switches topics when changing the selected plant.
> - **Only When Thirsty Mode & Multi-Plant Support:** Optionally skip the app in the rotation while moisture is above your watering threshold, and install the script under multiple names (e.g. `plant_monstera`, `plant_ficus`) to monitor several plants side by side.
