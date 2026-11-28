# Clear Map Location Names

**Editor class:** `MEH_ModuleClearMapLocationNames`

Hides baked-in terrain location labels within the module area.

## Setup

Resize its editor area to control the affected region. Resize the editor area and select which location types to clear. No object sync is required.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Location Types | CfgLocationTypes entries to change. Leave empty to change everything. | `['NameCity','NameCityCapital','NameLocal','NameVillage']` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
