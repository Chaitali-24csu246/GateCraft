# GateCraft · Logic studio
DEPLOYMENT: https://chaitali-24csu246.github.io/GateCraft/

A self-contained SVG logic workbench for Script Wars 2026, task 05. All runtime code is in index.html. No packages, build, network requests or external fonts.

![Half adder with both input signals high and the carry trace active](desktop.png)

<img src="mobile.png" width="300" alt="The same workspace in portrait, with signals flowing downwards">

## Run and explore

Open index.html or serve this directory with `python3 -m http.server 8000` and open http://localhost:8000. For GitHub Pages, put these files at the root of a public repository. In Settings → Pages select Deploy from a branch, main and / (root). Save and check the published URL in a fresh browser.

- Start with the half adder. Tap A and B. After two ticks, 00 gives Sum/Carry 00, 01 and 10 give 10, and 11 gives 01.
- Pick a part and tap the grid. Drag a body to move it. Select it to rotate (R) or delete (Delete). Tap the switch inside an input to flip it.
- Tap a source dot then a destination dot. Unrotated outputs are on the right in landscape and below in portrait. Fan-out is allowed. An input accepts one driver. Tap a wire to cut it. Escape cancels. Undo/redo moves between edit snapshots and pauses playback.
- Drag empty space to pan, pinch or scroll to zoom, or use Fit. Portrait turns the view without changing saved coordinates. The trace shows up to two LEDs over 48 ticks. Compact landscape hides the trace to prioritise editing.
- Step pauses and advances once. Speed controls ticks per second. Try Oscillator to see a self-connected inverter alternate. The LED follows a tick later.
- Load SR latch. Both controls normally read 1. Take S̅ low for at least four ticks and restore it to 1 to store Q=1. Repeat with R̅ to clear Q. Keep the other control high. Both low is invalid. Releasing both together can produce oscillation in this equal-delay digital model.

## Question 1 · Two ticks of the latch

The preset implements two cross-coupled NANDs, each made of AND followed by NOT. Initially nodes 2, 3, 6 and 7 hold 1, 0, 0 and 1 respectively. Q is node 3 and its complement is node 7. Switch node 1 to 0, leaving node 5 at 1.

| After commit | AND 2 | NOT 3 (Q) | AND 6 | NOT 7 | LED 4 | LED 8 |
| --- | --- | --- | --- | --- | --- | --- |
| Tick 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| Tick 2 | 0 | 1 | 0 | 1 | 0 | 1 |
| Tick 3 | 0 | 1 | 1 | 1 | 1 | 1 |
| Tick 4 | 0 | 1 | 1 | 0 | 1 | 1 |
| Tick 5 | 0 | 1 | 1 | 0 | 1 | 0 |

In stepSimulation(), incoming() snapshots node values into the inputs Map keyed by destination and pin. On tick 1, inputs.get('2:0') is 0 and inputs.get('2:1') is 1. Gate 2 writes 0 to nextStates. Gate 3 still reads gate 2's previous 1, so its next output is 0. Only the second loop copies nextStates into n.v.

On tick 2, gate 3 reads the committed 0 and produces 1. Gate 6 still sees Q=0. The new Q reaches gate 6 on tick 3 and gate 7 on tick 4. LEDs sample like other nodes, so their indication lags one tick. Unconnected inputs read 0.

Wires derive their signal from the source node. If gates read live wires and immediately propagated results, gate 3 could see gate 2's change on tick 1. Reordering nodes would then change the result. The snapshot also protects this implementation if only the commit loop changes. Each tick visits every wire and node a bounded number of times, with no recursive traversal or wait for stability.

## Question 2 · Deletion and IDs

Select XOR in the half adder. remove() calls record() for undo, filters out node 3, then removes every wire whose a or b equals 3. That drops 1→3, 2→3 and 3→5. reset() cancels selection, pending wiring, placement and drag, clears traces, saves and calls draw(). The SVG is rebuilt from the surviving graph, so all three paths, their hit areas, gate body and pins disappear. The counter updates and the Sum input reads 0. The LED itself samples that on the next tick. No per-gate handlers or timers remain because the board delegates pointer events and the simulator has one timer.

validate() rejects duplicate IDs and broken endpoints before replacing the board. add() computes one plus the largest current ID (or 1 on an empty board). With IDs 1, 4 and 19 the next is 20, even after import.

## JSON v1

```json
{"version":1,"tick":0,"nodes":[{"id":1,"t":0,"x":920,"y":680,"v":1,"label":"A","r":0},{"id":2,"t":5,"x":1200,"y":680,"v":1,"label":"LED","r":0}],"wires":[{"a":1,"b":2,"p":0}]}
```

- t indexes Input, AND, OR, NOT, XOR, LED from 0 through 5. v is the current bit. r counts clockwise quarter turns. Centres snap to 20 units on a 2400 × 1600 grid with an 80-unit margin. IDs are positive integers.
- a is the source ID, b the destination ID, p its zero-based input. Each source has one output. Limits are 200 nodes, 400 wires and 500,000 import bytes. Labels allow 1–8 letters (ASCII), digits, spaces or combining overlines.
- Export captures state, including feedback. Import and reload pause at the saved tick. Local storage key gatecraft1 updates on edits, every eight ticks, on pause and on page exit. View, playback settings, history and traces are temporary. Export before switching devices or clearing site data.
- Wire paths are schematic. Crossings are not junctions. Move parts if a path overlaps another part.

## Design references

[Logisim oscillation notes](https://cburch.com/logisim/docs/2.4.0/en/guide/prop/oscillate.html) informed the bounded simulation loop. [MDN pointer cancellation](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointercancel_event) informed drag rollback and the switch to pinch zoom.
