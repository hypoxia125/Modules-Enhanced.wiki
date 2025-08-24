# Register Teleporter

## Module Description
Registers the synchronized object to the teleporter pool. Activates the teleporter system if it has not been activated yet.

## Module Properties
See [[Module Properties]]

```
isGlobal = 2;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Name
- Description:  
  Display name of the teleporter in the teleporter menu. If a duplicate is found, it will adjust the name, adding a suffix number. If no name is provided, the grid of the object will be used instead.
- Accepts:  
  `String`
- Default:  
  `nil`

---

### Side
- Description:  
  Side that the teleporter will be registered to.
- Default:  
  `BLUFOR`

---

### Bi-Directional
- Description:  
  Determines if the teleporter can be traveled back through. if uni-directional, then you cannot enter the teleporter menu from the object once traveled.
- Default:  
  `True`

---

### Travel Time
- Description:  
  The travel time it takes for the player to reach the destination. A `-1` value will calculate the travel time based on distance.
- Accepts:  
  `Float`
- Default:  
  `-1`

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*
- Static Object
- Vehicle

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/RegisterTeleporter-Sync.png)

## Trigger Effects

### Activated
- Activating the synced trigger will register the object to the teleport system, allowing it to be traveled to.

### Deactivated
- None