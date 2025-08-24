# Trap Inventory

## Module Description
Traps inventories to have an explosive surprise. Can be used mainly on crates, though there has been success on vehicles and unit inventories, though not officially supported currently.

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Explosive Type
- Description:  
  Class name of `CfgAmmo` explosive. If using a grenade, the grenade fuse will have to burn before explosion.
- Accepts:  
  `CfgAmmo` classname
- Default:  
  `GrenadeHand`

---

### Explode Chance
- Description:  
  The chance that the trap will explode when opening.
- Default:  
  `25%`

---

### Can Disable
- Description 
  Allows the trap to be disabled.
- Default:  
  `Disabled`

---

### Persist After Opening
- Description:  
  Does not remove the trap upon a successful opening of the inventory. Does not apply to disabled inventories.
- Default:  
  `False`

## Object Synchronization

### Accepted Objects
- Crate(s)
- Vehicle(s)
- Units(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/TrapInventory-Sync.png)

## Trigger Effects
- Not compatible with triggers.