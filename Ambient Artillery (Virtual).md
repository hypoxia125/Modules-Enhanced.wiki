# Ambient Artillery (Virtual)

## Module Description
Creates ambient artillery at the given location without the use of entities. Can be enabled or disabled by a single repeatable trigger, or by deletion of the module.

## Module Arguments
### Shell Type
<em>The classname of a CfgAmmo shell class.</em>

Accepts: CfgAmmo Classname (Without "")

Default: Sh_82mm_AMOS

### Salvo Size
<em>The number of shots per salvo.</em>

Accepts: Whole Positive Integers > 0

Default: 6

### Salvo Interval
<em>The interval (seconds) between salvos.</em>

Accepts: Positive Integers >= 0

Default: 10

### Salvo Time Variation
<em>The random amount (0 to value) to add to the salvo interval.</em>

Accepts: Positive Float >= 0

Default: 5

### Shot Interval
<em>The time between salvos.</em>

Accepts: Positive Float >= 0

Default: 1

### Shot Time Variation
<em>The random amount (0 to value) to add to the shot interval.</em>

Accepts: Positive Float >= 0

Default: 1

## Sync
### Accepted Objects
- Trigger (Optional)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/AmbientArtillery-Sync.png)

## Trigger Effects
### Activation
Activation of the synced trigger (or lack of one) activates the module. Artillery will begin bombarding the area continuously according to provided settings until the trigger is deactivated, or module object is deleted.

### Deactivation
Deactivation of the synced trigger deactivates the module. Artillery will cease to fire after the current salvo is completed.