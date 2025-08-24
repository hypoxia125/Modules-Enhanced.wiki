# Vehicle Rearm

## Module Description
Rearms synchronized vehicles on a repeatable timer.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Time Delay
- Description:  
  Delay before the next rearm instance.
- Default:  
  `5 min`

---

### Rearm Tickets
- Description:
  How many times this module will rearm the vehicles.
- Accepts:  
  `Float`
- Default:  
  `1`

---

### Rearm Immedicate When Triggered
- Description:  
  When this module is triggered, it will immediately rearm the vehicle rather than waiting for the delay. Will then continue with delay if rearm count allows.
- Default:  
  `False`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*
- Vehicle(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/VehicleRearm-Sync.png)

## Trigger Effects

### Activated
- Activating the synced trigger will start the repeatable timer.

### Deactivated
- None