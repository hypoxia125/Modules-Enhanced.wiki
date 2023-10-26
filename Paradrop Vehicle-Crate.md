# Paradrop Vehicle/Crate

## Module Description
Paradrops a vehicle or crate to the module location. Code can be passed to the created vehicle/crate and/or crew after creation for inventory/crew customization.

## Module Arguments
### Vehicle/Crate Classname
<em>The CfgVehicles classname of a crate or vehicle.</em>

Accepts: CfgVehicle Classname (without "")

Default: B_supplyCrate_F

### Create Crew
<em>Creates a vehicle crew if the object created is a vehicle.</em>

Default: True

### Crew Side
<em>The side of the crew created.</em>

Default: BLUFOR

### Paradrop Height
<em>The height (ATL) where the object will be dropped from.</em>

Accepts:
- Positive Float
- -1 to drop from module height

Default: 200

### Parachute Deployment Height
<em>The height (ATL) where the parachute will be deployed. Cannot be greater than "Paradrop Height".</em>

Accepts: Positive Float < "Paradrop Height"

Default: 150

## Sync
### Accepted Objects
- Trigger (Required)

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/ParadropVehicleCrate-Sync.png)

## Trigger Effects
### Activated
Activating the synced trigger spawns the create/vehicle and begins the paradrop process.

### Deactivated
None