# Create Minefield

**Editor class:** `MEH_ModuleCreateMinefield`

Generates mines in the editor-defined area.

## Setup

Resize its editor area to control the affected region. Set the area away from friendly spawns, mine class list, density, planting side and map-marking behavior.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Placed By | What side placed the mines. Options: 0 = OPFOR, 1 = BLUFOR, 2 = GUER, 3 = CIVILIAN, 4 = UNKNOWN. | `4 (UNKNOWN)` |
| Mine Classes | Array of mine classnames.  Array of Strings | `['APERSMine']` |
| Mine Density | Density of the mines. Mines / 100 meters^2 This can crash or cause extremely long wait times if you make it too large of an area with too large of a density! Consider yourself warned! | `10` |
| Mark On Map For | What sides can see the minefield's area. Options: 0 = None, 1 = Allies, 2 = Everyone. | `0 (None)` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 0`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
