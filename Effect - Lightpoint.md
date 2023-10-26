# Effect - Lightpoint

## Module Description
Create a lightpoint and/or lightcone at the module position. This module functions in 3DEN allowing creators to see the lightpoint in real-time. Direction, Position, Pitch, Yaw, and Roll all affect the lightpoint. Delete the lightpoint by deleting the module object.

## Module Arguments
### Use Lightpoint
<em>Creates a lightpoint.</em>

Default: True

### Lightpoint Color
<em>Color of the light emitting from the lightpoint itself.</em>

Accepts: Array [R,G,B] - Values: 0-1

Default: [1,1,1]

### Lightpoint Ambient Color
<em>Color of the light around the lightpoint.</em>

Accepts: Array [R,G,B] - Values: 0-1

Default: [1,1,1]

### Lightpoint Intensity
<em>Overall brightness of the lightpoint.</em>

Accepts: Positive Float

Default: 500

### Show During Daylight
<em>Sets if light can be seen during the day. This only works for the light itself, not the flare.</em>

Default: True

### Use Flare
<em>Allows the lightpoint to use a flare. A flare is a bright center and appears similar to a star.</em>

Default: True

### Flare Size
<em>The size of the flare (meters)</em>

Accepts: Positive Float

Default: 0.5

### Flare Max Distance
<em>Render distance of the flare. Limited to view distance.</em>

Accepts: Positive Float

Default: 250

### Use Lightcone
<em>Creates a lightcone.</em>

Default: False

### Lightcone Color
<em>Color emitted from the lightcone itself.</em>

Accepts: Array [R,G,B] - Values: 0-1

Default: [1,1,1]

### Lightcone Ambient Color
<em>Color of the ambient light around the lightcone.</em>

Accepts: Array [R,G,B] - Values: 0-1

Default: [1,1,1]

### Lightcone Intensity
<em>Overall brightness of the lightcone.</em>

Accepts: Positive Float

Default: 1000

### Lightcone Params
<em>Sets the lightcone params.</em>

Accepts: Array of Numbers [outerAngle, innerAngle, fadeCoef]

Default: [120,30,1]

## Sync
### Accepted Objects
- Trigger (Optional)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/EffectLightpoint-Sync.png)

## Trigger Effects
### Activated
Activating the synced trigger creates the lightpoint.

### Deactivated
None