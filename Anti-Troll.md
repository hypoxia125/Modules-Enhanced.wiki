# Anti-Troll

**Editor class:** `MEH_ModuleAntiTroll`

Applies configurable penalties for friendly fire and team kills.

## Setup

Choose the affected side, damage/kill thresholds and punishments. Synchronize particular soldiers only when you want to limit who is affected.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Affected Side | Sets the following rules for the selected side. Options: 1 = BLUFOR, 0 = OPFOR, 2 = Independent, 3 = Civilian, 4 = All Sides, 5 = Synced Sides. | `1 (BLUFOR)` |
| Teamkill Threshold | Number of friendly kills needed to trigger punishment. | `1` |
| Teamkill Punish Type | Type of punishment for teamkillers Options: -1 = None, 0 = Suicide, 2 = Lightning Bolt, 3 = Throw, 4 = Launch. | `0 (Suicide)` |
| Team Damage Threshold | Number of team hits for punishment. | `10` |
| Team Damage Punish Type | Type of punishment for team damage Options: -1 = None, 0 = Suicide, 2 = Lightning Bolt, 3 = Throw, 4 = Launch. | `0 (Suicide)` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
