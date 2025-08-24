# Healing Area

## Module Description
Creates an area where infantry health can recover.
> [!NOTE]
> This is for vanilla only! Does not work with ACE.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;

canSetArea = 1;
canSetAreaShape = 1;
canSetAreaHeight = 1;
class AttributeValues {
    size3[] = {20, 20, -1};
    isRectangle = 0;
};
```

## Module Arguments

### Affected
- Description:  
  What types of units will be affected by this module.
- Default:  
  `Foot Soldiers`

### Rate
- Description:  
  Healing rate
- Default:  
  `0.10`

### Show Area Marker
- Description:  
  Shows a marker for the healing area on the map.
- Default:  
  `true`

### Show Area Marker 3D
- Description:  
  Shows a 3D area for the healing area in the player's interface.
- Default:  
  `true`

## Object Synchronization

### Accepted Objects
- None

## Trigger Effects
- Not compatible with triggers