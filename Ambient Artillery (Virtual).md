# Ambient Artillery (Virtual)

**Editor class:** `MEH_ModuleAmbientArtilleryVirtual`

Simulates artillery fire inside an editor-defined area without a physical gun.

## Setup

Resize its editor area to control the affected region. Set the impact area and shell/salvo timing. Sync a repeatable trigger to start and stop the bombardment, or leave it unsynchronized to start on mission initialization.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Shell Type | The classname of a CfgAmmo shell class. | `Sh_82mm_AMOS` |
| Salvo Size | The number of shots per salvo.  Whole Number > 0 | `6` |
| Salvo Interval | Interval between salvos.  Number >= 0 | `10` |
| Salvo Time Variation | Random amount (0 to value) to add to salvo interval.  Number >= 0 | `5` |
| Shot Interval | The time between salvos.  Number >= 0 | `1` |
| Shot Time Variation | Random amount (0 to value) to add to shot interval.  Number >= 0 | `1` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
