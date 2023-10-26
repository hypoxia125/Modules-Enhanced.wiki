# Create Minefield

## Module Description
Creates a minefield at the given location. Preview generated in 3DEN to represent the mine density. It <em>does not</em> tell you where the mines will be placed on mission start.

## Module Arguments
### Placed By
<em>The team that has ownership of the mines created.</em>

Default: UNKNOWN

### Mine Classes
<em>Array of mine classnames that will be evenly distributed throughout the minefield.</em>

Accepts: Array of Strings

Default: ["APERSMine"]

### Mine Density
<em>Density of the mines.</em>

<em>Mines / 100 meters^2</em>

Accepts: Positive Float

Default: 10

### Mark On Map For
<em>The sides that can see the minefield area.</em>

Default: None

## Sync
### Accepted Objects
None

## Trigger Effects
Not compatible with triggers