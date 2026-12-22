# Changelog

## Unreleased
- `preheat` status button: runs a script you choose with `entities: preheat:`, and turns red for
  15 minutes after the script starts.
- `stop_charge` status button: presses a charger's stop button you choose with
  `entities: stop_charge:`. It pulses green and only shows while the car is charging.
- `port_color` option for the charge port, separate from `accent_color`.
- The built-in car drawing is now light blue.

## 1.1.0
- Optional custom car image with `car_position: left` layout.
- Headlights and taillights in dark mode, with a headlamp beam across the range and text shadows.
- Fixed text column (`--ev-text-width`); a long status line spills over the car instead of shrinking it.
- `show_ok` and `debug` options.

## 1.0.0
- First release: auto-discovery of `kia_uvo` entities, Bubble-style battery bar, charging animations and status buttons.
