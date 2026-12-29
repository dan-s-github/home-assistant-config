# Changelog

Changes to the live Home Assistant setup that this repo can't show, because they
live in `.storage` or in gitignored folders such as `custom_components`.

## 2026-12-29: Spook cleanup

### Removed custom integrations

Spook flagged these as installed but unused: none was set up on the Integrations
page, in YAML, or needed by another integration. To bring one back, reinstall it
from the source below and restart Home Assistant.

| Integration | Domain | Source | Version removed |
| --- | --- | --- | --- |
| Adaptive Lighting | `adaptive_lighting` | HACS: [basnijholt/adaptive-lighting](https://github.com/basnijholt/adaptive-lighting) | v1.35.1 |
| Lightener | `lightener` | HACS: [fredck/lightener](https://github.com/fredck/lightener) | v2.4.0 |
| Watchman | `watchman` | HACS: [andreasbrett/thewatchman](https://github.com/andreasbrett/thewatchman) | v0.6.2-beta0 |
| Energy Meter | `energy_meter` | HACS: [zeronounours/HA-custom-component-energy-meter](https://github.com/zeronounours/HA-custom-component-energy-meter) | v1.1.2 |
| Hikvision NVR / IP Camera | `hikvision_next` | HACS: [maciej-or/hikvision_next](https://github.com/maciej-or/hikvision_next) | v1.1.1 |
| Apparent Temperature | `apparent_temperature` | Installed by hand in `custom_components/apparent_temperature` | unknown |
| Triad Audio Matrix | `triad-audio-matrix` | Installed by hand in `custom_components/triad_audio_matrix` | unknown |

Triad Audio Matrix is not Triad AMS (`triad_ams`), which is still installed and
runs the Media Player dashboard. Hikvision NVR / IP Camera was replaced by Hikvision
Bridge (`hikvision_bridge`), which provides the NVR and camera entities.

### Removed blueprint

- Dim lights based on sun elevation
  ([EvTheFuture/homeassistant-blueprints](https://github.com/EvTheFuture/homeassistant-blueprints/blob/master/blueprints/dim_lights_based_on_sun_elevation.yaml)):
  no automation used it. Removed from the instance and from `blueprints/automation/EvTheFuture/`.

### Removed public file

- `www/images/wtw_icons2.png`: anyone could download it without logging in, and no
  dashboard used it. Deleted from the instance and from this repo.

### Cleared long-term statistics

Deleted 21 long-term statistics whose entities no longer exist. Nothing used them.
The raw history is still in InfluxDB.

- Old weather sensors `home_{temperature,relative_humidity,pressure,wind_speed,wind_gust}`
  (2024-11 to 2026-11)
- Wi-Fi client counts `dmz_home`, `iot_home`, `wlan_home`, `temp_home`, `neeo_wifi`
  (renamed to `*_clients` in 2026-11; history from 2024-01)
- The `electricity_*_price*_template` sensors (one hour on 2026-11-25), left over from
  the move to the Electricity Billing NZ integration
- Electricity energy monitor (`current`, `energy`, `power`, `voltage`) and
  `grid_{export,import}_30m` (hours to a day of data each, since replaced)
- An inverter PV power sensor (2025-03 to 2026-04) and a Zehnder ComfoAir debug sensor
  (`heap_free`)

### Dashboards

Dead entity IDs on the Rooms, Sections, Media Player, Monitoring, Weather v2,
Formula 1 and Playground dashboards were pointed at current entities or removed.
