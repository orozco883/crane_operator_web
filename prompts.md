# Prompt Log

## 2026-12-01
- **Asked:** Read `AGENTS.md` and `spec.md`, review the Crane Operator web app draft for missing information and questions to answer before building, do not write app code, and record the request here.
- **Changed:** Created this prompt log entry. No app code was written.
- **Worked:** Yes. Reviewed the project guidance and draft specification; provided the review and pre-build questions.

## 2026-12-01
- **Asked:** Update `spec.md` with the construction management student audience, single-file browser/GitHub Pages implementation, controls, mobile support, timer, scoring, conservative load chart behavior, validation cases, difficulty levels, lift history, and educational disclaimer. Identify remaining questions, do not write app code, and update this log.
- **Changed:** Updated `spec.md` with the requested decisions and remaining pre-build questions. No app code was written.
- **Worked:** Yes. The updated specification and this request log entry are in place.

## 2026-12-01
- **Asked:** Finalize gameplay decisions using 5,000 lb, 8,000 lb, and 12,000 lb loads; proximity-based pickup and delivery with invalid-action messages; game-over at timeout or tip-over; restart; Easy, Medium, and Hard; and per-game lift history. Add a short overview and 4–6 build stages starting with a visual mockup, with tests after each stage. Keep the two extra features separate until the basic game passes validation. Do not write app code and update this log.
- **Changed:** Finalized the gameplay rules and defaults, added the overview and five staged build/test milestones, and recorded this request. No app code was written.
- **Worked:** Yes. The specification and prompt log were updated.

## 2026-12-01
- **Asked:** Read `spec.md` and build only Stage 1: a responsive visual mockup with a tower crane, construction site, loads, targets, capacity chart, timer, score, and control buttons. Use a professional construction theme and SVG or Canvas artwork. Do not implement gameplay or the two extra features; explain how to open and test the mockup; update this log.
- **Changed:** Created `index.html` with an inline-SVG construction scene, responsive static interface, capacity chart, sample status, disclaimer, and visibly inactive controls. No gameplay or extra-feature logic was added.
- **Worked:** Yes. Opened the page in a browser and checked the desktop and mobile layouts; at 390 px wide the page has no horizontal overflow.

## 2026-12-01
- **Asked:** Read `spec.md` and implement Stage 2 controls, pickup/delivery, and scoring while preserving the mockup, making all targets safely reachable, testing the functionality, and updating this log. The request also mentioned Stage 3 capacity, timer, tip-over, and restart behavior; scope was clarified and I was asked to proceed with Stage 2 only.
- **Changed:** Made arrow keys, mobile directional controls, and the pickup/release action functional; added proximity validation, status messages, live radius/load display, delivery scoring, and load-state updates. Positioned all three pickup/target pairs within the safe chart-radius range. Did not add capacity enforcement, timer, tip-over, restart, difficulty levels, or lift history.
- **Worked:** Yes. Browser tests verified invalid actions, delivery and +100 scoring for all three loads, mobile tap/hold movement, movement bounds, and no horizontal overflow at 390 px.

## 2026-12-01
- **Asked:** Read `spec.md` and implement Stage 3 capacity checks and warnings, tip-over animation, 120-second timer, game-over, Start and Restart. Run all validation cases, add actual results to `spec.md`, retest controls and deliveries, explain manual overload testing, and defer difficulty levels and lift history.
- **Changed:** Added conservative live capacity calculations, threshold warnings, crane tip-over and game-over, timer, and Start/Restart behavior to `index.html`. Added actual-versus-expected validation results to `spec.md`. Did not implement difficulty levels or lift history.
- **Worked:** Yes. All four calculation cases passed in the browser; integrated overload, warning, timer expiry, restart, keyboard deliveries, and mobile controls were also exercised.

## 2026-12-01
- **Asked:** Read `spec.md` and build only Stage 4 difficulty levels. Add Easy (180 seconds), Medium (120 seconds), and Hard (60 seconds), keep capacity rules unchanged, rerun all four validation cases, test each difficulty, record results in `spec.md`, and defer lift history.
- **Changed:** Added an accessible difficulty selector with the specified round durations and Stage 4 proximity tolerances, kept capacity calculations unchanged, and locked difficulty during active rounds in `index.html`. Updated the difficulty requirements and recorded timer, proximity, capacity regression, and mobile layout results in `spec.md`. Lift history remains unimplemented.
- **Worked:** Yes. Each timer expired at the specified duration and Restart restored it; proximity boundaries passed for all levels; all four capacity validation cases passed unchanged.

## 2026-12-01
- **Asked:** Read `spec.md` and build only Stage 5: add current-game lift history for successful and failed lifts with weight, operating radius, capacity percentage, and outcome; reset it for a new game; preserve the design and functionality; retest validation, difficulty, scoring, timer, and restart; record actual results; and remove temporary stage labels.
- **Changed:** Added the responsive lift-history table and event-time records to `index.html`; clears the table on Restart, which begins a new game. Removed temporary stage labels. Updated `spec.md` with Stage 5 requirements and actual history, timer, difficulty, scoring, restart, and capacity validation results.
- **Worked:** Yes. Successful deliveries, tip-over and timeout failures, invalid actions, and history reset behaved as specified. Difficulty timers, scoring, restart, all four capacity cases, and responsive layout checks passed.
