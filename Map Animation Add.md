# Map Animation Add

**Editor class:** `MEH_ModuleMapAnimationAdd`

Defines one step in a map-animation chain. This DEV module has no standalone initialization function.

## Setup

Sync [[Map Animation Start]] to the first Add module and each Add to its successor. Set animation time, zoom, delay and optional expression.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Animation Time | Time it takes to complete animation. | `3` |
| Zoom | Zoom of the map. Higher number means more zoomed out. | `0.25` |
| Animation Start Delay Time | The elapsed time from when the previous Map Animation Add module begins running until this particular animation is triggered. | `5` |
| Expression | Code to execute when this animation starts. | `true` |

## Module properties

- `isGlobal = 1`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
