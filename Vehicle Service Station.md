# Vehicle Service Station

**Editor class:** `MEH_ModuleVehicleServiceStation`

Repairs, rearms and refuels vehicles within an editor area.

## Setup

Resize its editor area to control the affected region. Place and size the area, select the permitted side, enabled services and per-tick rates. An optional repeatable trigger can switch the station on/off.

**Implementation note:** The editor control is named `Tickrate`, but the
callback reads `TickRate`. A non-default tick rate may not take effect.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Side | Side that Vehicle Service Station belongs to. Options: 0 = OPFOR, 1 = BLUFOR, 2 = INDEPENDENT, 3 = CIVILIAN. | `1 (BLUFOR)` |
| Rearm | Enable vehicle rearming. Rearms fully per tick. | `true` |
| Repair | Enable vehicle repairing | `true` |
| Repair Per Tick | Percent of vehicle to repair per tick. | `1` |
| Refuel | Enable vehicle refueling | `true` |
| Refuel Per Tick | Percent of vehicle to refuel per tick. | `1` |
| Tick Rate | Time (s) between each tick. | `1` |
| Show Global Map Marker | Show map marker on map for faction, or all factions. | `false` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
