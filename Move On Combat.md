# Move On Combat

## Module Description
Instructs units to remain in their designated positions until combat initiates. Optional delay can be configured.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Movement Delay
- Description:  
  The delay after the group engages in combat before they start moving.
- Accepts:  
  `Float`
- Default:  
  `0`

## Object Synchronization

### Accepted Objects
- Unit(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/MoveOnCombat-Sync.png)

## Trigger Effects
- Not compatible with triggers