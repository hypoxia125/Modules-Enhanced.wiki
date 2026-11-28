# Create Map Location

**Editor class:** `MEH_ModuleCreateMapLocation`

Creates a terrain location with a name, type and importance.

## Setup

Resize its editor area to control the affected region. Place and size the module over the desired location; choose the label and location type. No object sync is required.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Create Map Location | Creates a map location | `My Location` |
| Location Type | CfgLocationType selection to use for the created location. | `11` |
| Importance | Sets the importance value of the location | `1` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
