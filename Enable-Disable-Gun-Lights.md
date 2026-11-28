# Enable-Disable-Gun-Lights

**Editor class:** `MEH_ModuleEnableDisableGunLights`

Sets the flashlight state of synchronized infantry.

## Setup

Sync to `CAManBase` units. Choose on/off state and whether to add a missing flashlight attachment.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| State | State of the gun lights. Options: 0 = Auto, 1 = Always On, 2 = Always Off. | `0 (Auto)` |
| Add Attachment | Will force remove primary weapon pointer device and add the provided attachment below. | `false` |
| Force Add Flashlight | The CfgWeapons class flashlight to add. | `acc_flashlight` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
