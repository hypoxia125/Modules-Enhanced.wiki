# Inventory Sync

## Module Description
Description

## Module Properties
See [[Module Properties]]

```
isGlobal = 0;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Identifier
- Description:  
  Unique identifier for this inventory. Will sync with other inventories that share the same identifier. This is CASE SENSITIVE!
- Accepts:  
  `String`
- Default:  
  `myIdentifier`

> [!WARNING]
> The identifier is CaSe-SeNsItIvE

### Clear Identifier
- Description:  
  Clears all data in the above identifier upon mission start.
- Default:  
  `false`

### Save Location
- Description:  
  Determines what namespace to save the data to when synchronization happens.
- Default:  
  `Server`

> [!WARNING]
> Server + Client is an experimental feature. Use to save inventories to each player so they can enjoy future missions on their own away from the group.

### Add Editor Inventory
- Description:  
  If unselected, the container will be cleared before sync happens of all editor placed items.
- Default:  
  `true`

> [!NOTE]
> If you have two crates with two different editor inventories that share the same identifier, both inventories will be added to the data.

## Object Synchronization

### Accepted Objects
- Crate/Box/Inventory. Must inherit from `ReammoBox_F`.

## Trigger Effects
- Not compatible with triggers. 