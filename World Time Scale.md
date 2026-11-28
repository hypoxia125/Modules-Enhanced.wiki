# World Time Scale

**Editor class:** `MEH_ModuleWorldTimeScale`

Adjusts day and night progression to configurable real-time durations.

## Setup

Set the day and night scale durations; a synchronized trigger can update time scaling during a mission.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Day Duration (Real Hours) | How many REAL hours should the daytime period last? Lower = faster day speed, Higher = slower day speed Example: 2 hours = 6x faster day, 24 hours = 0.5x slower day Range: 0.2 to 240 hours | `12` |
| Night Duration (Real Hours) | How many REAL hours should the nighttime period last? Set to 1-2 hours for fast nights on persistent servers! Range: 0.2 to 240 hours | `12` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
