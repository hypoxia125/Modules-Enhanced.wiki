# Speed Limiter

## Module Description
Limits the speeds of connected vehicles for either all players, all AI, or both.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Speed
- Description:  
  Maximum speed that the vehicle will be limited to.
- Accepts:  
  `Float`
- Default:  
  `0`

---

### Affect Players
- Description:  
  Causes all players to have their speeds limited while in the connected vehicles.
- Default:  
  `True`

---

### Affect AI
- Description:  
  Causes all AI to have their speeds limited while in the connected vehicles.
- Default:
  `True`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*
- Vehicle(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/SpeedLimiter-Sync.png)

## Trigger Effects

### Activated
- Activating the synced trigger applies the speed limiter to all connected vehicles.

### Deactivated
- None