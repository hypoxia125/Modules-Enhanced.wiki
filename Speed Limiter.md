# Speed Limiter

## Module Description
Limits the speeds of connected vehicles for either all players, all AI, or both.

## Module Arguments
### Speed
<em>Maximum speed that the vehicle will be limited to.</em>

Accepts:
- Positive Float
- 0 to disable

Default: 0

### Affect Players
<em>Causes all players to have their speeds limited while in the connected vehicles.</em>

Default: True

### Affect AI
<em>Causes all AI to have their speeds limited while in the connected vehicles.</em>

## Sync
### Accepted Objects
- Trigger (Optional)
- Vehicle(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/SpeedLimiter-Sync.png)

## Trigger Effects
### Activated
Activating the synced trigger applies the speed limiter to all connected vehicles.

### Deactivated
None