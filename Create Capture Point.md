# Create Capture Point

**Editor class:** `MEH_ModuleCreateCapturePoint`

Defines a capturable area for the [[Capture Point System]].

## Setup

Resize its editor area to control the affected region. Set the area, capture time, letter, starting owner, and allowed capturing sides. Place a Capture Point System module in the mission.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Active On Start | Capturable upon game start. You can toggle capturability by setting on the server:  _module setVariable [MEH_Modules_CapturePoint_Active, true]; or _module setVariable [MEH_Modules_CapturePoint_Active, false]; | `true` |
| Capture Time | Time (s) to fully capture a neutral point, or to fully decapture an owned point. Total flip time is 2x this value. | `60` |
| Capture Rate Multiplier | Percent (0-1) to increase capture rate for every unit over one advantage. | `0.10` |
| Capture Point Letter | Letter for the capture point icon. | `A` |
| Owner On Start | What side owns this point at mission start? Options: 4 = None, 0 = OPFOR, 1 = BLUFOR, 2 = GUER, 3 = CIV. | `4 (None)` |
| OPFOR Can Capture | Can OPFOR forces capture this point? | `true` |
| BLUFOR Can Capture | Can BLUFOR forces capture this point? | `true` |
| GUER Can Capture | Can GUER forces capture this point? | `true` |
| Civilians Can Capture | Can Civilian forces capture this point? | `false` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 1`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
