# Create Paradrop Troop Transport

## Module Description

Creates actions for paradropping for every squad leader in synchronized vehicles. Once squad leader initiates paradrop, all squad members will paradrop out of said vehicle.

## Module Properties
See [[Module Properties]]

```
isGlobal = 2;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Chute Open Height (AGL)
- Description:  
  Sets what height the chute opens (AGL).
- Accepts:  
  `Float`
- Default:  
  `100`

### Chute Type
- Description:
  Sets the type of chute used in the paradrop.
- Default:  
  `Steerable Parachute`

### Trailing Smoke
- Description:  
  Options for trailing smoke.
- Default:  
  `None`

## Object Synchronization

### Accepted Objects
- Vehicle(s)

## Trigger Effects
- Not compatible with triggers.