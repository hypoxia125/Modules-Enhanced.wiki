# Enable/Disable Gun Lights

## Module Description
Changes the flashlight On/Off state of the unit's group. Affects player units as well.

## Module Arguments
### State
<em>The state of the gun lights</em>

Default: Auto

### Add Attachment
<em> This will force removal of the primary weapon's pointer device and add the provided attachment in "Force Add Flashlight".</em>

Default: False

### Force Add Flashlight
<em>The CfgWeapons class of a flashlight to add.</em>

Accepts: CfgWeapons classname (without "")

Default: acc_flashlight

## Sync
### Accepted Objects
- Trigger (Optional)
- Unit(s)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/EnableDisableGunLights-Sync.png)

## Trigger Effects
### Activated
Activation of the synced trigger will activate the module causing all of the group's lights to change state.

### Deactivated
None