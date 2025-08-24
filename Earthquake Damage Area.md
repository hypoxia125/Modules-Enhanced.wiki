
# Earthquake Damage Area

## Module Description
Defines an area for the connected Earthquake Epicenter module to damage buildings during the earthquake. Damage is directly related to the magnitude of the quake. A magnitude of 3 will result in all buildings being damaged 30% while also having 30% of those buildings be completely destroyed

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Mission Buildings
- Description:  
  Add user placed buildings to the list of damage/destroyed buildings in this area.
- Default:  
  `true`

### Terrain Buildings
- Description:  
  Add terrain buildings to the list of damage/destroyed buildings in this area.
- Default:  
  `true`

### Terrain Walls
- Description:  
  Add terrain walls to the list of damage/destroyed buildings in this area.
- Default:  
  `false`
> [!CAUTION]
> This is very resource intensive!

### Terrain Trees
- Description:  
  Add terrain trees to the list of damage/destroyed buildings in this area.
- Default:  
  `false`
> [!CAUTION]
> This is very resource intensive!

### Terrain Powerlines
- Description:  
  Add terrain powerlines to the list of damage/destroyed buildings in this area.
- Default:  
  `false`
> [!CAUTION]
> This is very resource intensive!

## Object Synchronization

### Accepted Objects
- Earthquake Epicenter

## Trigger Effects
- Not trigger compatible 