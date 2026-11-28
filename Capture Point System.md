# Capture Point System

**Editor class:** `MEH_ModuleCapturePointSystem`

Runs linked capture points, updates capture progress, and optionally shows a capture HUD.

## Setup

Place one system module and one or more [[Create Capture Point]] modules. Set the UI, debugging and update rate on the system module. The update rate is in milliseconds and has a minimum of 1000 ms.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| SystemChat Debug | Enables systemchat messages on all clients. | `false` |
| Update Rate | Rate at which the system updates all capture points (ms) - min 1000ms | `1000` |
| Show UI | Toggles the in-game capture UI for all capture points. | `true` |

The editor also contains two **sample code** fields (vanilla scripted-event and
CBA-event examples). They are reference text, not required configuration.
For custom capture logic, subscribe to `MEH_Modules_CapturePoint_OwnerChanged`;
the event supplies the point module, old side, new side and point letter.

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 0`
- `isDisposable = 0`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
