# Communication Jammer

**Editor class:** `MEH_ModuleCommunicationJammer`

Creates a jamming field that affects GPS/map and communications according to distance.

## Setup

Resize the editor area, choose a falloff formula and set its `k` modifier. Optionally synchronize **one** object to move the jammer with it. Linking multiple objects disables the jammer.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Jam Formula | The formula used to calculate the jam amount. Based on distance of player to the jammer center/object. Normalized for max radius of the module area. Options: 0 = Linear, 1 = Quadratic, 2 = Exponential, 3 = Logarithmic, 4 = Inverse, 5 = Sine, 6 = Sigmoid. | `0 (Linear)` |
| k | Modifier of the formula.  Quadratic: The steepness changes with k. Exponential: Larger k makes the drop-off faster. Logarithmic: k adjust how gradual the fall-off is. Inverse: Steeper curves for larger k. Sine: Frequency increases with k. Sigmoid: The S-Curve becomes steeper as k increases. | `1` |
| Visualize Radius | Shows colored spheres that indicate the strength of the jamming depending on formula selected and k value.  Green: 0-49% Yellow: 50-74% Red: 75-100% Options: 0 = NONE, 1 = 2D Circumference, 2 = 3D Area, 3 = 3D Circumference. | `0 (NONE)` |

## Module properties

- `isGlobal = 2`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.
