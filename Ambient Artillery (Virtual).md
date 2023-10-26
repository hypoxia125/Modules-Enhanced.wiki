# Ambient Artillery (Virtual)

## Module Description:
Creates ambient artillery at the given location without the use of entities. Can be enabled or disabled by a single repeatable trigger, or by deletion of the module.

## Module Arguments:
#### <font color="#569cd6">Shell Type</font>
The classname of a CfgAmmo shell class.

Accepts: CfgAmmo Classname (Without "")

Default: Sh_82mm_AMOS

#### <font color="#569cd6">Salvo Size</font>
The number of shots per salvo.

Accepts: Whole Positive Integers > 0

Default: 6

#### <font color="#569cd6">Salvo Interval</font>
The interval (seconds) between salvos.

Accepts: Positive Integers >= 0

Default: 10

#### <font color="#569cd6">Salvo Time Variation</font>
The random amount (0 to value) to add to the salvo interval.

Accepts: Positive Float >= 0

Default: 5

#### <font color="#569cd6">Shot Interval</font>
The time between salvos.

Accepts: Positive Float >= 0

Default: 1

#### <font color="#569cd6">Shot Time Variation</font>
The random amount (0 to value) to add to the shot interval.

Accepts: Positive Float >= 0

Default: 1

## Sync
#### <font color="#569cd6">Accepted Objects</font>
- Trigger

![Example](img\AmbientArtillery-Sync.png)

## Trigger Effects
#### <font color="#569cd6">Activation</font>
Activation of the synced trigger (or lack of one) activates the module. Artillery will begin bombarding the area continuously according to provided settings until the trigger is deactivated, or module object is deleted.

#### <font color="#569cd6">Deactivation</font>
Deactivation of the synced trigger deactivates the module. Artillery will cease to fire after the current salvo is completed.