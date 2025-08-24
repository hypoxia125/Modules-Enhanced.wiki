
# Flare Launcher

## Module Description
Launches flare rounds at user defined intervals.
> [!NOTE]
> Arma 3 has a maximum of 64 individual dynamic lights that can be shown at once. If you go over this, glitches can occur so don't overdo it!

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 1;
isDisposable = 0;
is3DEN = 1;
```

## Module Arguments

### Flare Color
- Description:  
  Really?
- Default:  
  `Random - 60s`

### Time Between Launches
- Description:  
  Time between each of the flare launches (seconds).
- Accepts:  
  `Number`
- Default:  
  `30`

### Launch Randomness
- Description:  
  Time between each of the flare launches (seconds).
- Accepts:  
  Specifies the percentage of randomness applied to the base interval between launches. The interval will vary within a range calculated as ±X% of the base interval. For example, if the base interval is 30 seconds and randomness is 20%, the launch interval will vary between 24 and 36 seconds. Use this parameter to simulate unpredictability in launch timing.
- Default:  
  `0.10`

### Flare Deploy Height Min
- Description:  
  Minimum height the flare.
- Accepts:  
  `Number`
- Default:  
  `100`

### Flare Deploy Height Max
- Description:  
  Maximum height the flare.
- Accepts:  
  `Number`
- Default:  
  `250`

### Launch Dispersion
- Description:  
  How much the shell direction can vary from a perfect 90* straight-up path.
- Accepts:  
  `Number`
- Default:  
  `30`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*  

## Trigger Effects

### Activation
- Activation of the synced trigger (or absence of one) activates the module.

### Deactivation
- Deactivation of the synced trigger stops the module.  