# Trap Inventory

## Module Description
Traps inventories to have an explosive surprise. Can be used mainly on crates, though there has been success on vehicles and unit inventories, though not officially supported currently.

## Module Arguments
### Explosive Type
<em>Classname of CfgAmmo explosive. If using a grenade, the grenade fuse will have to burn before explosion (not instant).</em>

Accepts: CfgAmmo classname (without "")

Default: GrenadeHand

### Explode Chance
<em>The chance (0 to 1) that the trap will explode when opening.</em>

Accepts: Positive Float (0 to 1)

Default: 0.5

### Can Disable
<em>Allows the trap to be disabled.</em>

Default: Disabled

### Persist After Opening
<em>Does not remove the trap upon a successful opening of the inventory. Does not apply to disabled inventories.</em>

Default: False

## Sync
### Accepted Objects
- Crate(s)
- Vehicle(s)
- Units(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/TrapInventory-Sync.png)

## Trigger Effects
Not compatible with triggers.