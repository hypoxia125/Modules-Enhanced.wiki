# Flare Launcher

**Editor class:** `MEH_ModuleEffectFlareLauncher`

Fires flare rounds on a configurable interval.

## Setup

Place the launcher and choose color, launch interval, randomness, dispersion and deployment height. A repeatable synchronized trigger can control it.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Flare Color | Color of the flare to be launched. | `21` |
| Time Between Launches | Time between each of the flare launches (seconds). | `30` |
| Launch Randomness | Specifies the percentage of randomness applied to the base interval between launches. The interval will vary within a range calculated as ±X% of the base interval. For example, if the base interval is 30 seconds and randomness is 20%, the launch interval will vary between 24 and 36 seconds. Use this parameter to simulate unpredictability in launch timing. | `0.10` |
| Flare Deploy Height - Min | Minimum height the flare will deploy at. | `100` |
| Flare Deploy Height - Min | Maximum height the flare will deploy at. | `250` |
| Launch Dispersion Angle | How much the shell direction can vary from a perfect 90* straight-up path. | `30` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
