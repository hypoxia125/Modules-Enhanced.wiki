# Fade Screen

**Editor class:** `MEH_ModuleFadeScreen`

Fades a player screen to or from a chosen color.

## Setup

Set fade direction, color and duration. Use a synchronized trigger to schedule the fade rather than running it on mission start.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| In/Out | Is the module going to fade in, or fade out? Options: 0 = In, 1 = Out. | `1 (Out)` |
| Color | Color of the fade Options: 0 = Black, 1 = White. | `0 (Black)` |
| Fade Duration (s) | How long it takes for the screen to fade | `1` |

## Module properties

- `isGlobal = 1`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
