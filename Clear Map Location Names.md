# Clear Map Location Names

## Module Description
This module removes baked in location text on the map.

## Module Properties
See [[Module Properties]]
```
isGlobal = 2;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;

canSetArea = 1;
canSetAreaShape = 1;
class AttributeValues {
    size3[] = {50, 50, -1};
    isRectangle = 0;
};
```

## Module Arguments

### Location Types
- Description:  
  `Array` of location types. See: [A3 Wiki](https://community.bistudio.com/wiki/Location#Arma_3)
- Accepts:  
  `Array of Strings`
- Default:  
  `["NameCity","NameCityCapital","NameLocal","NameVillage"]`

## Object Synchronization

### Accepted Objects
- None