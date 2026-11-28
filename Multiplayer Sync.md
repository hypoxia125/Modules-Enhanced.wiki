# Multiplayer Sync

**Editor class:** `MEH_ModuleMPSync`

Waits for a minimum number of players or a timeout before releasing the multiplayer start gate.

## Setup

Set the minimum player count, maximum wait time and mission namespace variable to set when synchronization completes. While waiting, players are temporarily disabled and shown a waiting screen. The module does not run in single-player missions.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Minimum Players | Minimum players to start the game. | `1` |
| Timeout | Max time (s) to wait before starting mission. | `30` |
| Variable To Set | Mission namespace variable set to `true` when synchronization completes. Use `waitUntil { myVariable }` to gate mission scripts. | `MEH_Modules_MPSync_SyncComplete` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
