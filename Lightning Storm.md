# Lightning Storm

## Module Description
Creates a lightning storm at the given location. Frequency, randomness, and area damage radius can be configured. Can be enabled or disabled by a single repeatable trigger, or by deletion of the module.

## Module Arguments
### Time Between Strikes
<em>The time in seconds between lightning strikes.</em>

Accepts: Positive Float

Default: 0.25

### Strike Randomness
<em>The amount of time in seconds from 0 to value to add to the "Time Between Strikes"</em>

Accepts: Non-Negative Float

Default: 0.5

### Damage Area
<em>The radius (meters) around the strike that will be erased from existance by Zeus himself.</em>

Accepts: Non-Negative Float

Default: 15

## Sync
### Accepted Objects
- Trigger (Optional)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/LightningStorm-Sync.png)

## Trigger Effects
### Activation
Activation of the synced trigger (or lack of one) activates the module. Lightning will begin to reign down from the heavens until either the module is deleted or the trigger deactivates.
### Deactivation
Stops the lightning storm.