# Vehicle Mine Jammer

**Editor class:** `MEH_ModuleVehicleMineJammer`

Protects synchronized vehicles against nearby mines.

## Setup

Sync to one or more vehicles. Set the detection radius and whether mines explode instead of being disabled.

**Implementation note:** The editor exposes `Radius`, but the callback reads
`Distance`. Changing Radius may not change the runtime detection distance,
which falls back to 10 m.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Radius | Radius aroiund the vehicle that the jamming occurs. | `10` |
| Explode On Jam | Detonates mines instead of jamming them. | `false` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
