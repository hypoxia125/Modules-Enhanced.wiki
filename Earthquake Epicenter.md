# Earthquake Epicenter

**Editor class:** `MEH_ModuleEarthquakeEpicenter`

Creates a magnitude-based earthquake with sound and camera shake. Linked damage areas determine which buildings can be damaged.

## Setup

Set magnitude and sync one or more [[Earthquake Damage Area]] modules if structural damage is desired. A synchronized trigger can delay activation.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Magnitude | Controls earthquake sound, camera shake and building damage on a scale from 1 to 10. | `5` |

## Module properties

- `isGlobal = 1`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
