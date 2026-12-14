# ha-blueprints

Home Assistant blueprints and scripts.

## Blueprints

Import each one in Home Assistant under Settings → Automations & scenes →
Blueprints → Import blueprint, using the file's GitHub URL.

| File | What it does |
| --- | --- |
| `blueprints/hue_tap_dial_sonos_volume.yaml` | Turns a Philips Hue Tap Dial (paired to a Hue Bridge) into a Sonos volume knob. Reads the rotary step count, so a fast spin moves further than a slow turn. Adjusts every speaker in a group together. |
| `blueprints/hue_tap_dial_sonos_buttons.yaml` | Assigns a tap action and a hold action to each of the Tap Dial's four buttons: transport controls, mute, ungroup, cycling through Sonos favorites, or playing one specific favorite. Optional spoken announcement of the favorite's name. |

## Scripts

| File | What it does |
| --- | --- |
| `scripts/import_sonos_favorites.yaml` | Copies Sonos favorites from `sensor.sonos_favorites` into a to-do list (name as the item, Sonos ID as its description) so the buttons blueprint can cycle through the unchecked items. Paste it into a new script in YAML mode. |
