# Crane Operator Web App

## Overview
Build a browser-based crane game for construction management students. Players move a crane hook to pick up loads and deliver them while learning how operating radius affects capacity. The app is a simplified educational simulation, not a real crane safety tool; it must not be used for real-world crane operation, lift planning, or safety decisions.

## Purpose and Audience
Teach construction management students about crane capacity and safe lifting through a short interactive game.

## Platform
- Implement the app in one `index.html` file containing all HTML, CSS, and JavaScript.
- The file must run directly in a modern browser and be publishable on GitHub Pages, without a build step or server-side code.
- Support current desktop and mobile versions of Chrome, Edge, Firefox, and Safari.

## Basic Gameplay
- Show a side-view construction site with a crane, three loads, and marked delivery targets. Each load has its own pickup location and target.
- The three loads weigh 5,000 lb, 8,000 lb, and 12,000 lb. All are available from the start; the player may deliver them in any order and may carry only one at a time.
- Start the selected difficulty's countdown when the player presses Start. Medium is the default at 120 seconds.
- Award 100 points for each load successfully delivered. There is no penalty for an invalid pickup or release attempt.
- End the game when the timer reaches zero or the crane tips over. After game over, disable crane controls and load actions. Show a Restart button that starts a new game with the timer, score, load positions, and carried load reset.

### Controls and Delivery
- Left and right arrow keys move the trolley toward smaller and larger operating radii, respectively. Up and down arrow keys raise and lower the hook.
- Each movement step changes the corresponding game-world position by 1 ft. Movement is clamped to the 50–150 ft operating-radius range and a 0–30 ft hook-height range.
- On mobile, provide on-screen directional buttons and a pickup/release button. Holding a directional button repeats movement at the same step size as the keyboard.
- The spacebar attempts to pick up a load when the hook is not carrying one, or release the carried load when it is.
- A pickup is valid when the hook is within the selected difficulty's tolerance of an available load and within 1 ft of ground level. If more than one load is in range, pick up the nearest.
- A delivery is valid when the hook is within the selected difficulty's tolerance of the carried load's marked target and within 1 ft of ground level. A valid delivery removes the load and awards 100 points.
- Invalid pickup and release attempts show a visible status message and leave the game state unchanged. An invalid release does not drop the load.
- Display the timer, score, current load and weight, operating radius, capacity chart, safety warnings, and clear game-over state.
- Provide visible keyboard focus and communicate safety status with text or icons as well as color.

## Load Capacity and Safety
Use this example crane load chart:

| Radius (ft) | Capacity (lb) |
|---|---:|
| 50 | 20,000 |
| 75 | 13,000 |
| 100 | 9,000 |
| 125 | 7,000 |
| 150 | 5,500 |

For a radius between chart values, conservatively use the capacity at the next larger chart radius. For example, at 74 ft use the 75-ft capacity; at 76 ft use the 100-ft capacity. The operating radius is clamped to the chart range.

Load percentage = load weight / allowed capacity * 100.

Warn at or above 90%. Tip over only when the load percentage is above 100%; exactly 100% triggers a warning but does not tip over. Check capacity when a load is picked up and whenever the operating radius changes while carrying it. A tip-over ends the game immediately.

## Extra Features
Implement each feature only after the basic game has passed the validation cases below. Keep these features in separate build stages; do not combine them into the basic-game implementation.

### Difficulty Levels
Offer Easy, Medium, and Hard. Difficulty sets the round duration and pickup/delivery proximity tolerance:

| Difficulty | Round duration | Pickup/delivery tolerance |
|---|---:|---:|
| Easy | 180 seconds | 10 ft |
| Medium (default) | 120 seconds | 5 ft |
| Hard | 60 seconds | 2 ft |

The difficulty selector cannot change during an active round. The selected difficulty does not change load weights, the capacity chart, or the safety thresholds.

### Lift History
Show a history for the current game only. Record each successfully delivered load as successful, including its weight, operating radius, and capacity percentage at delivery. Record a failed lift if the game ends by tip-over or timeout while a load is being carried, including its weight, operating radius, and capacity percentage when the game ends. Invalid pickup/release attempts do not create history entries. Clear the history whenever Restart starts a new game.

## Look and Feel
- Use a construction theme with yellow, black, and gray colors.
- Use a clear, simple responsive layout for desktop and mobile devices.
- Make controls, load targets, status messages, and safety warnings easy to distinguish.

## Validation
Hand-calculated cases for the capacity calculation and safety thresholds:

| Radius | Load | Capacity used | Load percentage | Expected result |
|---:|---:|---:|---:|---|
| 100 ft | 8,100 lb | 9,000 lb | 90% | Warning |
| 74 ft | 11,700 lb | 13,000 lb | 90% | Warning |
| 75 ft | 13,000 lb | 13,000 lb | 100% | Warning, no tip-over |
| 76 ft | 10,000 lb | 9,000 lb | 111.11% | Tip-over |

### Validation Results

Executed the cases against the app's live capacity calculator in the browser. At 76 ft the warning threshold is also met; the more severe over-capacity/tip-over alert is displayed.

| Radius | Load | Capacity expected / actual | Load percentage expected / actual | Warning expected / actual | Tip-over expected / actual | Result |
|---:|---:|---:|---:|---|---|---|
| 100 ft | 8,100 lb | 9,000 / 9,000 lb | 90% / 90.00% | Yes / Yes | No / No | Pass |
| 74 ft | 11,700 lb | 13,000 / 13,000 lb | 90% / 90.00% | Yes / Yes | No / No | Pass |
| 75 ft | 13,000 lb | 13,000 / 13,000 lb | 100% / 100.00% | Yes / Yes | No / No | Pass |
| 76 ft | 10,000 lb | 9,000 / 9,000 lb | 111.11% / 111.11% | Yes / Yes, overload alert | Yes / Yes | Pass |

Integration check: the playable 12,000 lb load displayed a warning at 74 ft (92.31%) and tipped the crane over at 76 ft (133.33%). The exact 10,000 lb validation weight is not one of the playable loads, so that row was tested directly with the same capacity calculator used by gameplay.

### Stage 4 Results

Browser tests confirmed the selected duration, timeout, restart behavior, and proximity boundaries. The selector is disabled during an active round. Easy accepted pickup and delivery at exactly 10 ft; Medium accepted at 5 ft and rejected at 6 ft; Hard accepted at 2 ft and rejected at larger distances.

| Difficulty | Expected duration / actual | Expected tolerance / actual | Timeout and Restart | Result |
|---|---|---|---|---|
| Easy | 180 sec / 180 sec (03:00) | 10 ft / 10 ft | Timed out at 180 sec; Restart restored 03:00 | Pass |
| Medium | 120 sec / 120 sec (02:00) | 5 ft / 5 ft | Timed out at 120 sec; Restart restored 02:00 | Pass |
| Hard | 60 sec / 60 sec (01:00) | 2 ft / 2 ft | Timed out at 60 sec; Restart restored 01:00 | Pass |

Capacity regression cases were rerun after adding difficulty selection. Results were identical at every difficulty:

| Radius | Load | Actual capacity | Actual percentage | Warning | Tip-over | Result |
|---:|---:|---:|---:|---|---|---|
| 100 ft | 8,100 lb | 9,000 lb | 90.00% | Yes | No | Pass |
| 74 ft | 11,700 lb | 13,000 lb | 90.00% | Yes | No | Pass |
| 75 ft | 13,000 lb | 13,000 lb | 100.00% | Yes | No | Pass |
| 76 ft | 10,000 lb | 9,000 lb | 111.11% | Yes | Yes | Pass |

The mobile layout was also checked at 390 px with no horizontal overflow. Lift history was not part of Stage 4 and is covered by the Stage 5 results below.

### Stage 5 Results

Browser tests confirmed successful and failed lifts are recorded with the weight, operating radius, capacity percentage, and outcome captured at delivery or game end. Invalid pickup and release attempts created no entries. Restart cleared the history and reset the score, timer, load positions, and carried load.

| Test | Actual result | Outcome |
|---|---|---|
| Successful 5,000 lb delivery | 51 ft · 38.46% · Successful | Pass |
| Successful 8,000 lb delivery | 61 ft · 61.54% · Successful | Pass |
| Successful 12,000 lb delivery | 69 ft · 92.31% · Successful | Pass |
| Deliver all three loads | Three history rows; score 300 | Pass |
| Tip-over while carrying 12,000 lb | 76 ft · 133.33% · Failed | Pass |
| Hard timeout while carrying 8,000 lb | 60 ft · 61.54% · Failed | Pass |
| Timeout without a carried load | No history entry | Pass |
| Restart after completed or failed lifts | History cleared; selected timer and score reset | Pass |
| Invalid pickup/release | No history entry; carried load unchanged on invalid release | Pass |

The Easy, Medium, and Hard timers and restart behavior were retested at 180, 120, and 60 seconds respectively. All four hand-calculated capacity cases were rerun and passed unchanged:

| Radius | Load | Actual capacity | Actual percentage | Warning | Tip-over | Result |
|---:|---:|---:|---:|---|---|---|
| 100 ft | 8,100 lb | 9,000 lb | 90.00% | Yes | No | Pass |
| 74 ft | 11,700 lb | 13,000 lb | 90.00% | Yes | No | Pass |
| 75 ft | 13,000 lb | 13,000 lb | 100.00% | Yes | No | Pass |
| 76 ft | 10,000 lb | 9,000 lb | 111.11% | Yes | Yes | Pass |

No page errors or horizontal overflow occurred at 320, 390, or 1440 px. Temporary stage labels were removed from the interface.

## Out of Scope
- Real-world crane certification.
- Advanced crane physics.
- Actual construction lift planning.

## Build Stages

### 1. Visual Mockup
Create the responsive scene and interface using static sample values. Do not implement game logic or either extra feature yet.

**Test after this stage:** Open the page on desktop and a mobile-sized viewport. Check that the crane, loads, targets, controls, chart, timer, score, and disclaimer are visible, readable, and not overlapping.

### 2. Basic Controls and Load Interaction
Implement keyboard and mobile movement, pickup/release proximity checks, status messages, load positions, and successful delivery scoring. Do not implement difficulty levels or lift history.

**Test after this stage:** Verify each direction moves the correct part of the crane by one step and respects bounds; test pickup/release inside and outside the allowed proximity; confirm invalid attempts show a message and do not change state; confirm successful deliveries remove the load and add 100 points.

### 3. Basic Capacity, Timer, and Game Completion
Implement the chart calculation, warning and tip-over behavior, countdown, game-over state, and Restart. Do not implement difficulty levels or lift history.

**Test after this stage:** Run every hand-calculated validation case above; verify capacity is rechecked as radius changes while carrying a load; verify the timer starts on Start, game controls stop at timeout or tip-over, and Restart resets the basic game. Confirm the full basic game passes these checks before proceeding.

### 4. Difficulty Levels
Add Easy, Medium, and Hard round durations and proximity tolerances as specified, without changing capacity or safety rules.

**Test after this stage:** Verify each level's round duration and pickup/delivery tolerance; confirm Medium matches the basic game's 120-second and 5-ft behavior and all capacity validation cases still pass.

### 5. Lift History
Add current-game records for successful and failed lifts, including weight, operating radius, capacity percentage, and outcome; reset them on Restart.

**Test after this stage:** Verify successful deliveries are recorded once with delivery-time values; tip-over or timeout while carrying records a failed lift with game-end values; invalid actions do not create entries; and Restart clears the history while resetting the game.
