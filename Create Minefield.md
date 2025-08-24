# Create Minefield

## Module Description
Creates a minefield at the specified location. A preview is generated in 3DEN to represent the mine density. It *does not* indicate the exact placement of mines at mission start.

## Module Properties
See [[Module Properties]]

```
functionPriority = 1;
isGlobal = 0;
isTriggerActivated = 0;
isDisposable = 0;
is3DEN = 1;
```

## Module Arguments

### Placed By
- Description:  
  The team that has ownership of the created mines.  
- Default:  
  `UNKNOWN`

### Mine Classes
- Description:  
  Array of mine class names evenly distributed throughout the minefield. Add additional classes of same time to increase weighted selection.  
- Accepts:  
  `CfgAmmo` mine classname
- Default:  
  `APERSMine`

### Mine Density
- Description:  
  Density of the mines, measured in mines per 100 square meters.  
- Default:  
  `10`

### Mark On Map For
- Description:  
  The sides that can view the minefield area on the map.  
- Default:  
  `None`

## Object Synchronization

### Accepted Objects
- None

## Trigger Effects
- Not compatible with triggers.
