# Crane Operator Web App

## Purpose
Create an interactive crane game that teaches users about crane capacity and safe lifting.

## Inputs
- Keyboard controls for moving the trolley and hook.
- Loads with different weights.
- Crane operating radius from 50 to 150 feet.

## Calculations
Use the following example crane load chart:

| Radius (ft) | Capacity (lb) |
|---|---|
| 50 | 20000 |
| 75 | 13000 |
| 100 | 9000 |
| 125 | 7000 |
| 150 | 5500 |

Use the next larger radius when between chart values.

Load percentage = load weight / allowed capacity * 100.

Warn at 90% and tip over above 100%.

## Outputs
- Interactive crane and construction site.
- Current load weight and radius.
- Load capacity chart.
- Safety warnings.
- Timer and score.

## Look and Feel
Use a construction theme with yellow, black, and gray colors. Include clear controls and a simple layout that also works on mobile devices.

## Validation
Hand calculation:
At a radius of 100 ft, the capacity is 9000 lb.
A load of 8100 lb uses 90% of the capacity and should trigger a warning.

## Out of Scope
- Real-world crane certification.
- Advanced crane physics.
- Actual construction lift planning.
