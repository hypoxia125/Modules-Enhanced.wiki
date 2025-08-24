# Delete Respawn Position

## Module Description
Deletes the respawn created by the vanilla "Respawn Position" module.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments
- None

## Object Synchronization

### Accepted Objects
- Trigger *(Required)*  
- Module(s) - `"ModuleRespawnPosition_F"`

![Sync Example](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/DeleteRespawnPosition-Sync.png)

## Trigger Effects

### Activation
- Activating the synced trigger executes the module, deleting all synchronized "ModuleRespawnPosition_F" module data, effectively removing the respawn.

### Deactivation
- None
