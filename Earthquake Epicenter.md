
# Earthquake Epicenter

## Module Description
Defines an area for the connected Earthquake Epicenter module to damage buildings during the earthquake. Magnitude is based on the Richter Scale and will effect the camera shake power and frequency as well as duration of the quake.

## Module Properties
See [[Module Properties]]

```
isGlobal = 1;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Magnitude
- Description:  
  Richter Scale Magnitude | Logarithmic Scale: 1-10
- Default:  
  `5`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*  

## Trigger Effects

### Activation
- Activation of the synced trigger (or absence of one) activates the module.

### Deactivation
- Nothing