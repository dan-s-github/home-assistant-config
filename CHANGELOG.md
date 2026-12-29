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
| Apparent Temperature | `apparent_temperature` | Installed by hand in `custom_components/apparent_temperature` | unknown |
| Triad Audio Matrix | `triad-audio-matrix` | Installed by hand in `custom_components/triad_audio_matrix` | unknown |

Triad Audio Matrix is not Triad AMS (`triad_ams`), which is still installed and
runs the Media Player dashboard.

### Dashboards

Dead entity IDs on the Rooms, Sections, Media Player, Monitoring, Weather v2,
Formula 1 and Playground dashboards were pointed at current entities or removed.
