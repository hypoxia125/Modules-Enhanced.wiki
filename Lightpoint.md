# Lightpoint

**Editor class:** `MEH_ModuleEffectLightpoint`

Creates local light, flare and optional cone effects.

## Setup

Place at the light source and configure the color, intensity and which components are enabled. A trigger may delay activation.

If no trigger is synchronized, trigger-capable modules generally initialize immediately; when linked, activation is controlled by the trigger.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Use Lightpoint | Create a lightpoint with the below parameters. | `true` |
| Lightpoint Color - Red | Red value for lightpoint color. | `1` |
| Lightpoint Color - Green | Green value for lightpoint color. | `1` |
| Lightpoint Color - Blue | Blue value for lightpoint color. | `1` |
| Lightpoint Ambient Color - Red | Red value for ambient color. | `1` |
| Lightpoint Ambient Color - Green | Green value for ambient color. | `1` |
| Lightpoint Ambient Color - Blue | Blue value for ambient color. | `1` |
| Lightpoint Intensity | Overall brightness of the lightpoint.  Number > 0 | `500` |
| Show During Daylight | Sets if light can be seen during the day. Only for the light itself, not the flare. | `true` |
| Use Flare | Enable flare at lightpoint position. | `true` |
| Flare Size | Size in meters of the flare.  Number > 0 | `0.5` |
| Flare Max Distance | Maximum distance in meters that the flare is rendered.  Number > 0 | `250` |
| Use Lightcone | — | `false` |
| Lightcone Color - Red | Red value for lightcone color. | `1` |
| Lightcone Color - Green | Green value for lightcone color. | `1` |
| Lightcone Color - Blue | Blue value for lightcone color. | `1` |
| Lightcone Ambient Color - Red | Red value for ambient color. | `1` |
| Lightcone Ambient Color - Green | Green value for ambient color. | `1` |
| Lightcone Ambient Color - Blue | Blue value for ambient color. | `1` |
| Lightcone Intensity | — | `1000` |
| Lightcone Outer Angle | The degrees of the outer edges from the center. | `120` |
| Lightcone Inner Angle | The degrees of the inner edges from the center. | `30` |
| Lightcone Fade Coef | How much the lightcone fades per a distance. | `1` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 1`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
