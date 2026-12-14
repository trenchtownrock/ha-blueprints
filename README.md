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

Paste each one into a new script in YAML mode.

| File | What it does |
| --- | --- |
| `scripts/import_sonos_favorites.yaml` | Copies Sonos favorites from `sensor.sonos_favorites` into a to-do list (name as the item, Sonos ID as its description) so the buttons blueprint can cycle through the unchecked items. Can take new items' names from a names list, and can remove items whose favorite no longer exists, with a limit on how many go per run. |
| `scripts/sync_sonos_favorite_names.yaml` | Keeps one spoken name per favorite across every to-do list whose entity ID ends in `_dial_favorites`, using a names list (`todo.sonos_favorite_names`) as its memory. |

## Automations

Paste each one into a new automation in YAML mode.

| File | What it does |
| --- | --- |
| `automations/sonos_favorites_auto_import.yaml` | Runs the import on the names list and every dial list when the Sonos favorites change, then syncs names. |
| `automations/sonos_favorites_sync_names.yaml` | Runs the name sync every 2 minutes. |
