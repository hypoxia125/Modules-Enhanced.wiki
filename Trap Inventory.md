# Trap Inventory

**Editor class:** `MEH_ModuleTrapInventory`

Arms synchronized inventories to detonate when accessed.

## Setup

Sync to one or more containers. Select explosive type, chance, whether it may be disabled and whether the trap persists.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Explosive Type | Classname of CfgAmmo explosive. If using a grenade, the grenade fuse will have to burn before explosion (not instant). | `GrenadeHand` |
| Explode Chance | Chance (0 to 1) that the trap will explode when opening. | `0.25` |
| Can Disable | Allows the trap to be disabled. View tooltips of values for more information. Options: 0 = Disabled, 1 = Anyone, 2 = Require Equipment, 3 = Require Specialist. | `0 (Disabled)` |
| Persist After Opening | — | `false` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
