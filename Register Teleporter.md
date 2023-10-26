# Register Teleporter

## Module Description
Registers the synchronized object to the teleporter pool. Activates the teleporter system if it has not been activated yet.

## Module Arguments
### Name
<em>Display name of the teleporter in the teleporter menu. If a duplicate is found, it will adjust the name adding a suffix number. If no name is provided, the grid of the object will be used as the name.</em>

Accepts: Text

Default:

### Side
<em>Side that the teleporter will be registered to.</em>

Default: Blufor

### Bi-Directional
<em>Determines if the teleporter can be traveled back through. If uni-directional, then you cannot enter the teleporter menu from the object once traveled.</em>

Default: True

### Travel Time
<em>The travel time it takes for the player to reach the destination.</em>

Accepts:
- Non-Negative Float
- -1 to allow module to decide based on distance

Default: -1

## Sync
### Accepted Objects
- Trigger (Optional)
- Static Object
- Vehicle

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/RegisterTeleporter-Sync.png)

## Trigger Effects
### Activated
Activating the synced trigger will register the object to the teleport system, allowing it to be traveled to.

### Deactivated
None