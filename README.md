---
# Machine-readable spec — for AI assistants helping users configure this script
script_id: script.sunrise_alarm
version: "1.0"
description: >-
  Perceptual sunrise alarm script for Home Assistant. Exponential brightness
  curve with HS color (red → warm yellow) crossover to color temperature
  (warm white → daylight). Off-cancels supported. Single-instance mode.
compatibility: "Bulbs supporting both hs_color and color_temp_kelvin in Home Assistant"
fields:
  light_entity:       {type: string, required: true,  description: "Entity ID of the light"}
  duration_minutes:   {type: number, default: 30,     description: "Total ramp duration (minutes)"}
  steps:              {type: number, default: 30,     description: "Discrete steps (one per minute at default)"}
  start_brightness_pct: {type: number, default: 1,   description: "Starting brightness %"}
  end_brightness_pct:   {type: number, default: 30,  description: "Ending brightness %"}
  start_hue:          {type: number, default: 0,     description: "Starting hue in degrees (0 = red)"}
  start_saturation:   {type: number, default: 100,   description: "Starting saturation %"}
  end_hue:            {type: number, default: 35,    description: "Hue at HS→CT crossover (warm orange-yellow)"}
  end_saturation:     {type: number, default: 20,    description: "Saturation at HS→CT crossover"}
  crossover_pct:      {type: number, default: 65,    description: "% through ramp to switch HS→CT"}
  start_ct_k:         {type: number, default: 2700,  description: "Color temp (K) at crossover"}
  end_ct_k:           {type: number, default: 4000,  description: "Color temp (K) at end of ramp"}
behavior:
  off_cancels: true
  mode: single
  max_exceeded: silent
---

# ha-sunrise-alarm

A Home Assistant script that runs a perceptual sunrise wake-up light ramp. Unlike a simple brightness timer, this uses an exponential brightness curve that matches how humans perceive light — staying dim for most of the ramp and brightening noticeably only in the final minutes, like a real sunrise.

Color starts as deep red and shifts through orange and warm yellow (HS color mode), then crosses over to color temperature for the final phase (warm white → daylight white).

Tested on the [IKEA KAJPLATS E26 color + white spectrum bulb](https://www.ikea.com/us/en/p/kajplats-led-bulb-e26-1100-lumen-smart-color-and-white-spectrum-globe-opal-30611462/) via Zigbee2MQTT.

## Requirements

Your bulb must support **both**:
- `hs_color` (hue/saturation color mode)
- `color_temp_kelvin` (color temperature mode)

Any Zigbee, Z-Wave, Matter, or Wi-Fi bulb that exposes both modes in Home Assistant will work. Pure white-spectrum (CT only) or RGB-only bulbs are **not compatible**.

To check: in HA Developer Tools → States, find your light entity and confirm it supports both `hs` and `color_temp` color modes.

## Installation

1. **Copy the script** into your HA config:

   ```bash
   cp sunrise_alarm.yaml <config>/scripts/sunrise_alarm.yaml
   ```

2. **Register the scripts directory** in `configuration.yaml` (skip if you already include scripts from a directory):

   ```yaml
   script: !include_dir_merge_named scripts/
   ```

   Alternatively, paste the contents of `sunrise_alarm.yaml` into your existing `scripts.yaml`.

3. **Reload scripts** in HA: Developer Tools → YAML → Reload Scripts

4. **Verify** the script appears in Developer Tools → Actions as `script.sunrise_alarm`.

5. **Test** before setting up your real alarm:

   In Developer Tools → Actions, call:
   ```yaml
   action: script.sunrise_alarm
   data:
     light_entity: light.your_bedroom_lamp
     duration_minutes: 1
     steps: 6
   ```
   Your light should complete the full color progression in 1 minute. Turn the light off mid-run to confirm off-cancels works.

## Minimal Example

```yaml
action: script.sunrise_alarm
data:
  light_entity: light.bedroom_lamp
```

All other parameters use defaults: 30-minute ramp, 1%→30% brightness, red→warm yellow→4000K.

## Full Example

See [`example_automation.yaml`](example_automation.yaml) for a complete automation with every parameter annotated.

## Tuning the HS→CT Crossover

The switch from HS color mode to color temperature is a discrete jump — visible on some bulbs. To minimize it:

- `end_hue` and `end_saturation` set the HS color at the moment of crossover.
- `start_ct_k` is the CT value the bulb switches to immediately after.
- The goal: make these look the same on your specific bulb.

**Recommended starting point** (works well on IKEA KAJPLATS):
```yaml
end_hue: 35
end_saturation: 20
start_ct_k: 2700
```

**If you see a jump toward blue/cool at crossover:** lower `start_ct_k` (try 2400K) or raise `end_hue` toward 40–45.

**If you see a jump toward orange/warm at crossover:** raise `start_ct_k` toward 3000K or lower `end_saturation` toward 10.

Use the 1-minute / 6-step test to iterate quickly.

## How the Perceptual Curve Works

Human perception of brightness is logarithmic — doubling the light output doesn't feel twice as bright. A linear ramp from 1% to 30% feels like most of the change happens at the end.

This script uses an exponential curve:

```
brightness(i) = start_b × (end_b / start_b) ^ ((i-1) / (steps-1))
```

With defaults (1%→30%, 30 steps):

| Minute | Brightness |
|--------|------------|
| 1      | 1%         |
| 5      | 2%         |
| 10     | 3%         |
| 15     | 5%         |
| 20     | 9%         |
| 25     | 17%        |
| 30     | 30%        |

The light spends most of the ramp below 10% — dim enough to not wake you immediately, but steadily building.

## Extending

These features are intentionally out of scope for v1. They can be layered on top:

**Snooze:** In a wrapper automation, detect if the light turns off then back on within a few minutes and call `script.sunrise_alarm` again.

**Already-awake skip:** Add a condition before the `script.sunrise_alarm` call that checks a presence or motion sensor. If the person is already moving, skip the ramp.

**Post-ramp notification:** Add an action after the script call in your automation to send a weather summary or morning briefing via `notify`.

## License

MIT. See [LICENSE](LICENSE).
