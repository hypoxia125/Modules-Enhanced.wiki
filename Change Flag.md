# Change Flag

**Editor class:** `MEH_ModuleChangeFlag`

Changes the flag texture or replaces the flag object.

## Setup

Sync to a `FlagCarrier`-derived object. Pick texture-only or replacement mode; for a custom texture, enter a valid texture path.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Mode | Changes if the flag should be fully replaced, or texture changed. Options: 0 = Replace Flag Texture, 1 = Replace Flag Object Entirely. | `0 (Replace Flag Texture)` |
| New Flag | Flag to replace current flag with. | `Flag_MEH_F` |
| Custom Texture Path | Path to custom texture. | `\z\meh\addons\common\data\textures\flags\flag_MEH_co.paa` |
| Retain Variable Name | Retains variable name upon changing flags. Keeps user variable defined in Object:Init.VariableName in flag's attributes. | `true` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
