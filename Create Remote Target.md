# Create Remote Target

## Module Description
This module broadcasts a synchronized object to a side's datalink. If no object is synchronized, a dummy target will be created instead.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Side
- Description:  
  Side where broadcast to datalink is sent.
- Default:  
  `BLUFOR`

### Time
- Description:  
  How long the object will be broadcast on the datalink.
- Default:  
  `15 minutes`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*  
- Vehicle

## Trigger Effects

### Activation
- Activation of the synced trigger (or absence of one) activates the module.

### Deactivation
- Deactivation of the synced trigger stops the module.  