# Origami dashboard

A Home Assistant dashboard built from [Origami](https://github.com/hazymorning/origami) parts, adapted to this home. The whole dashboard lives in [`origami-dashboard.yaml`](origami-dashboard.yaml): paste it via **Edit dashboard → three-dot menu → Raw configuration editor**, replacing everything so it starts with `views:`.

## What's in it

- **Room pop-ups**: Woonkamer, Keuken, Slaapkamer, Meterkast, Werkkamer, Badkamer, Hal, Balkon (Eetkamer is a placeholder until it has devices)
- **Favorieten**: quick rows for music, TV, lights, server and the washing machine
- **Muziek**: speaker picker (Shield + Chrome cast), playback controls, group volume
- **TV**: NVIDIA Shield with power, stepped volume, app launchers and a D-pad
- **Lampen**: every light in one list (no light group needed), each row toggling on tap with a power button next to a slider that only appears for dimmable lights, plus the 4 Woonkamer scenes
- **Server**: HA/NAS/Proxmox status, updates, backups, maintenance actions
- **Navbar**: bottom navigation bar with badges, a media player bar and a pop-up for scenes
- **Wasmachine notification** (Origami Notifications): notifies when the washing machine runs

## Requirements

HACS:

- [Bubble Card](https://github.com/CLOMaker/bubble-card) 3.4+ with **Bubble Card Tools** and the Origami modules Base, Popup, Header, Tiles, Button, Slider, Media, Graph
- [Origami](https://github.com/hazymorning/origami) (theme, font, notifications, weather, header)
- [navbar-card](https://github.com/joseluisq/navbar-card)

`configuration.yaml` (then restart HA):

```yaml
frontend:
  extra_module_url:
    - /hacsfiles/origami/origami-header.js
```

## Helpers (Settings → Devices & services → Helpers)

| Helper | Type | Details |
|---|---|---|
| Selected speaker | Dropdown (`input_select.selected_speaker`) | Options: `media_player.shield`, `media_player.chrome` |
| Group volume | Template → Number (`number.group_volume`) | Unit `%`; state and set-value action below |

**Group volume state template:**

```jinja
{% set s = states('input_select.selected_speaker') %}
{% set v = (state_attr(s, 'group_members') or [s]) | map('state_attr', 'volume_level') | select('number') | list %}
{{ (v | sum / v | count * 100) | round if v else 0 }}
```

**Group volume set-value action** (choose script *Set group volume*, edit in YAML):

```yaml
action: script.set_group_volume
data:
  speaker: "{{ states('input_select.selected_speaker') }}"
  volume: "{{ value }}"
```

## Scripts

Paste in YAML mode (**Settings → Automations & scenes → Scripts → Create script → Edit in YAML**):

- [**Playback**](https://raw.githubusercontent.com/hazymorning/origami/main/dashboard/music/playback.yaml) — run/play row keys
- [**Set group volume**](https://raw.githubusercontent.com/hazymorning/origami/main/dashboard/music/set-group-volume.yaml) — sets volume across a speaker group

## Scenes

Create these four Woonkamer scenes (**Settings → Automations & scenes → Scenes**). Suggested brightness/color:

| Scene | Brightness | Color |
|---|---|---|
| `scene.woonkamer_ochtend` | ~80 % | warm white |
| `scene.woonkamer_avond` | ~45 % | warm white |
| `scene.woonkamer_film` | ~20 % | dim warm |
| `scene.woonkamer_nacht` | ~10 % | very dim |

The scenes are the four Woonkamer scenes (**Settings → Automations & scenes → Scenes**). Suggested brightness/color:

## Things to check

- TV app buttons: open **Developer tools → States → `media_player.woonkamer_shield_tv`** and match the `source:` values in the TV pop-up to the actual `source_list`.
- Home Assistant runs on the Raspberry Pi; the Server pop-up uses the `raspberry_pi` / `nas` / `prox1` Docker Monitoring sensors and the backup sensors.
- Temperature/humidity mapping: ewelink sensors `_` = Balkon, `_2` = Keuken, `_3` = Woonkamer, `_4` = Badkamer, `_5` = Werkkamer.

## Workflow

Changes are made on `vibe/...` branches with pull requests against `main`, so diffs can be reviewed before they land. Back up HA before pasting a new version of the dashboard.
