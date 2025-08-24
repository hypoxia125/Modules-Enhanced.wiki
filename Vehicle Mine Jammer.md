# Vehicle Mine Jammer

## Module Description
Turns synchronized vehicles into mine jamming vehicles. Can either disable or destroy mines.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Radius
- Description:  
  Radius (meters) around the vehicle where mines will be affected.
- Accepts:  
  `Float`
- Default:  
  `10`

---

### Explode On Jam
- Description:  
  Causes mines to explode when in range of the vehicle instead of becoming disabled.
- Default:  
  `False`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*
- Vehicle(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/VehicleMineJammer-Sync.png)

## Trigger Effects

### Activated
- Activation of the synced trigger activates the mine jamming abilities of the synced vehicles.

### Deactivated
- None