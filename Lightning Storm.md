# Lightning Storm

**Editor class:** `MEH_ModuleLightningStorm`

Creates repeated lightning strikes within an editor area.

## Setup

Resize its editor area to control the affected region. Set area, strike interval/randomness and damage. A repeatable trigger can start and stop strikes.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Time Between Strikes | Time (seconds) between each strike of lightning. | `5` |
| Strike Randomness | Specifies the percentage of randomness applied to the base interval between strikees. The interval will vary within a range calculated as ±X% of the base interval. For example, if the base interval is 30 seconds and randomness is 20%, the strike interval will vary between 24 and 36 seconds. Use this parameter to simulate unpredictability in strike timing. | `1` |
| Damage Area | Area around each strike to vaporize objects. | `15` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 1`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
