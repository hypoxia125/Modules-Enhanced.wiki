# Infantry Spawner

**Editor class:** `MEH_ModuleInfantrySpawner`

Spawns configured infantry squads with a unit limit, respawn tickets and behavior.

## Setup

Resize its editor area to control the affected region. Set side, unit class array, squad size, unit limit, ticket/time limits and deactivation radius. For routes choose “Use Connected WP Modules” and sync to first [[Spawner Waypoint]] module(s). A trigger can start spawning.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Side | Side of the spawned units Options: 0 = OPFOR, 1 = BLUFOR, 2 = INDEPENDENT, 3 = CIVILIAN. | `0 (OPFOR)` |
| Units | Array of units available to pick from. Increase unit selection weight by adding additional of the same type. | `['O_Soldier_TL_F', 'O_Soldier_GL_F', 'O_Soldier_F', 'O_soldier_AR_F']` |
| Unit Limit | Maximum amount of units this spawner creates. Will wait to spawn more if there are alive units greater than or equal to this value. | `16` |
| Units Per Squad | Number of units per squad. | `8` |
| Unit Respawn Time | Time until module spawns units. | `15*60` |
| Respawn Tickets | Number of respawns the module will perform before shutting down. This is a total unit amount, not a respawn instance amount. | `64` |
| Deactivation Radius | Radius (m) that a unit from a different side must be from the spawner center in order to deactivate the spawner. | `100` |
| Wait For Full Squad | Waits for the available unit limit to reach a point where a full squad can be spawned at once. Otherwise, it will continue to trickle in units as there are available slots. | `true` |
| Unit Logic | Logic that units perform upon spawning. Options: 0 = Patrol, 1 = Garrison, 2 = Use Connected WP Modules, 3 = None. | `0 (Patrol)` |
| Expression | Code to execute on each group that is spawned. Passed arguments are: [0: Group, 1: Waypoints] | `true` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
