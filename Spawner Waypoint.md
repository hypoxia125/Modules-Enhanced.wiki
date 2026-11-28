# Spawner Waypoint

**Editor class:** `MEH_ModuleSpawnerWaypoint`

Defines a waypoint node for [[Infantry Spawner]] route chains.

## Setup

Set waypoint type and Branch Chance (0–100). Sync the spawner to possible first nodes, then sync each node to its possible successors. At a fork, Chance values are relative weights: 75 and 25 means a 75%/25% split. Zero excludes that node.

For example, sync an Infantry Spawner to **Start**, then Start to **Left** and
**Right** with weights 75 and 25. Continue either branch with more waypoint
modules as needed. Each group chooses one route; already-visited nodes are
skipped to prevent loops. Eden Sync links are bidirectional, so avoid linking
branches together unintentionally. The old Waypoint Index attribute is removed.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Waypoint Type | Type of waypoint to create for spawner group. Options: 0 = MOVE, 1 = SEEK AND DESTROY, 2 = SENTRY. | `0 (MOVE)` |
| Branch Chance | Relative weight (0-100) when multiple waypoints are connected to the previous module. For example, 75 and 25 give a 75% / 25% split. Zero excludes this branch. | `100` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 0`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
