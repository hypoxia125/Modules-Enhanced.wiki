# Lightning Storm

## Module Description
Creates a lightning storm at the given location. Frequency, randomness, and area damage radius can be configured. Can be enabled or disabled by a single repeatable trigger, or by deletion of the module.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 1;
isDisposable = 0;
is3DEN = 1;
```

## Module Arguments

### Time Between Strikes
- Description:  
  The time in seconds between lightning strikes.
- Accepts:  
  `Float`
- Default:  
  `5`

---

### Strike Randomness
- Description:  
  Specifies the percentage of randomness applied to the base interval between strikes. The interval will vary within a range calculated as +-X% of the base interval. For example, if the base interval is 30 seconds and randomness is 20%, the strike interval will vary between 24 and 36 seconds. Use this parameter to simulate unpredictability in strike timing.
- Default:  
  `100%`

---

### Damage Area
- Description:  
  The radius (meters) around each strike to vaporize objects.
- Default:  
  `15`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/LightningStorm-Sync.png)

## Trigger Effects

### Activation
- Activation of the synced trigger (or lack of one) activates the module. Lightning will begin to reign down from the heavens until either the module is deleted or the trigger deactivates.

---

### Deactivation
- Stops the lightning storm.