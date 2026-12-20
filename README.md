# GATECRAFT

**Interactive Digital Logic Workbench | Version 2026.1**

SCRIPT WARS.OS 2026, Challenge 05: a graph-backed digital logic simulator with an editable SVG workbench and a synchronous, feedback-safe simulation engine.

## Quick Start

Open `index.html` in a current browser, or publish this directory on any static web host. There is no build command, package installation, backend, or application server.

For consistent origin-based storage and browser APIs, use an HTTPS static host or localhost rather than relying on browser-specific `file:` storage behavior.

The initial board is a real Half Adder. On a fresh visit, input A is seeded HIGH, B is LOW, and the actual engine advances three ticks before the workspace opens. Existing valid local saves take precedence over this demonstration.

1. Click a library component to add it near the viewport center, or drag it onto the board.
2. Drag components to reposition them. Positions snap to a 24-unit grid.
3. Click an output pin, then a free input pin, to connect them. Escape cancels the preview.
4. Click a toggle to change its external setting. An amber indicator marks an uncommitted change.
5. Press **Step** or **S** to commit exactly one tick. Use **Run** for controlled playback.
6. Select components or wires to inspect their real states. Delete removes the selected objects and connected references.
7. Use **Export** for a portable JSON file. Autosave stores the current circuit in this browser.

## Delivery Status

The application and native regression suite are implemented. Source-level inspection was performed through repository file tools. No browser, JavaScript runtime, terminal runner, or screenshot-capture tool was available in the authoring environment.

Consequently, this documentation does **not** claim that the browser tests passed, that interactive acceptance testing was executed, or that screenshots were captured. The executable checks and manual verification procedure below are provided so those results can be established in a real browser.

| Deliverable | Status |
| --- | --- |
| Self-contained static application | Implemented in `index.html` |
| Circuit model, SVG renderer, interactions, simulation | Implemented; browser execution not verified here |
| Half Adder and complementary-seeded SR-Latch | Implemented using actual nodes and wires |
| JSON import/export and local persistence | Implemented; browser file and refresh behavior require execution |
| Native regression checks | 33 checks implemented; no pre-recorded passing results |
| Technical challenge answers | Included below using source variable names |
| Requested genuine screenshots | Not captured; see the capture checklist |

## Files And Dependencies

The complete application is contained in `index.html`, including HTML, custom CSS, SVG symbols, JavaScript modules, and tests. `README.md` is the accompanying documentation.

The simulation uses native JavaScript, Maps and Sets, SVG, DOM APIs, Pointer Events, `requestAnimationFrame`, controlled `setTimeout` scheduling, JSON, localStorage, and native file/Blob/URL APIs. There are no circuit, graph, rendering, UI-component, or testing libraries.

DM Sans and IBM Plex Mono are requested from Google Fonts, with system fallbacks. A host-required Tailwind browser CDN tag is present in the document; the application uses custom CSS, not Tailwind utility classes or components. The graph and simulation do not depend on that script.

## Workspace Architecture

The single-file packaging is deliberate. Responsibilities are separated into named modules and classes inside one strict-mode closure rather than split across deployable JavaScript files.

| Module | Responsibility |
| --- | --- |
| `CONFIG`, `DEFINITIONS` | Limits, dimensions, grid spacing, component descriptions and pin counts |
| `Graph` | Authoritative graph, mutation functions, pin and connection indexes, graph validation |
| `Logic` | Pure AND, OR, NOT, XOR, and NOR functions |
| `Simulation` | Snapshots, input resolution, second buffer, commit, signatures and histories |
| `Scheduler` | A single managed simulation timer with generation-based cancellation |
| `Presets` | Graph-based Half Adder, SR-Latch, AND, XOR, and NOT demonstrations |
| `Serialization` | Versioned snapshots and complete candidate-graph import validation |
| `StorageAdapter` | Actual storage reads/writes using the same serialization path |
| `Geometry` | Pin coordinates, rounded orthogonal paths, bounds, preview geometry |
| `Renderer` | Persistent SVG element records and incremental signal/geometry updates |
| `Workspace` | Pointer interactions, snapping, selection gestures, pan/zoom, placement and wiring |
| `Analysis` | Iterative cycle detection and real-engine combinational truth tables |
| `Tests` | Native checks against production modules |
| `App` | UI transactions, history, inspector, controls, diagnostics, persistence orchestration |

For inspection and native testing, these modules are exposed as `window.GateCraft`. The live graph is available as `GateCraft.App.circuit`. The DOM is never read to infer connectivity or calculate logic.

## Circuit Model

`Graph.createCircuit()` creates a circuit with these authoritative collections:

| Field | Meaning |
| --- | --- |
| `nodes: Map` | Component ID to component data |
| `pins: Map` | Stable pin ID to pin data |
| `wires: Map` | Wire ID to directed connection data |
| `inputDrivers: Map` | Input pin ID to its sole driving wire ID |
| `outgoing: Map` | Output pin ID to a Set of outgoing wire IDs |
| `usedIds: Set` | Reserved circuit, node, pin, and wire IDs |
| `sim.currentStates: Map` | Committed output pin values |
| `sim.nextStates: Map` | The other simulation buffer |
| `sim.initialStates: Map` | Output seeds used for Reset |
| `view` | The shared camera's zoom and pan offsets |
| `preset` | Optional educational role references, never precomputed circuit results |

A node stores `id`, `type`, `x`, `y`, `width`, `height`, `label`, `ref`, `inputPinIds`, `outputPinIds`, `clockPeriod`, and `state`. Its state contains the external `input` setting, committed `output`, and `lastChange` tick.

A pin stores `id`, `nodeId`, direction in `type`, `index`, and its committed `value`. Pin identity is independent of screen coordinates. Moving a component does not recreate its pins or wires.

A wire stores `id`, `from: {nodeId, pinId}`, `to: {nodeId, pinId}`, and its actual committed binary `value`.

Central mutation functions are `Graph.addNode()`, `moveNode()`, `deleteNode()`, `addWire()`, `deleteWire()`, `toggleInput()`, and `clearCircuit()`. Structural UI edits pass through `App.edit()`, which pauses playback, records an undo transaction, guards the mutation, validates the result, renders, and schedules persistence.

Input changes intentionally do not pause playback. Actual component dragging pauses only after the pointer crosses the movement threshold. A simple click on a source can therefore change an input while Run remains active.

## Components And Logic

| A | B | AND | OR | XOR | NOR |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 |

| A | NOT |
| --- | --- |
| 0 | 1 |
| 1 | 0 |

Every evaluator in `Logic` checks its input count and binary values. Results are integer 0 or 1.

Toggle Input is an external source with one output. LED Output has one input and no outputs. The optional Clock Input flips at a configurable tick half-period from 1 to 120 ticks; it uses the same source-state buffer as all other components and has no separate clock interval.

## Connection Rules

Only an existing output pin can drive an existing input pin. Output fan-out is supported. Each input has at most one driver. Undriven inputs read 0.

`Graph.validateConnection()` rejects missing endpoints, wrong direction, multiple drivers, duplicate connections, direct self-connections, and exceeding the connection limit. LEDs have no output pins, so they cannot be wire sources. Feedback through distinct gates is explicitly supported.

The preview follows board-space pointer coordinates. Compatible unconnected input pins are highlighted. A rejected connection does not alter the graph; the preview remains available to choose another destination.

## Geometry And Rendering

`screenToBoardCoordinates()` first subtracts the SVG's browser-space bounding rectangle and camera translation, then divides by the camera zoom. Placement, dragging, wire previews, and pointer-centered zoom all use this conversion.

`Geometry.localPinPosition()` derives pin offsets from the component schema. `Geometry.pinPosition()` adds the authoritative node position. Rounded orthogonal wire paths connect those actual coordinates, with outer routes for backward feedback wires.

`Renderer.nodes`, `Renderer.pins`, and `Renderer.wires` hold SVG element records. `renderWorkspace()` adds missing records and removes orphan records after edits. `updateNodeGeometry()` follows indexed incoming/outgoing connections rather than scanning the DOM. Pointer geometry rendering is coalesced through `requestAnimationFrame` and flushed when dragging ends.

Normal ticks call `Renderer.updateSignals()`, not a complete SVG reconstruction. Wire and pin colors come from graph values. LED brightness comes from its real incoming value. LOW uses muted blue-gray; HIGH uses mint/cyan-green. Invalid conditions use amber or red. Animations never determine a signal value, and reduced-motion preferences disable decorative transitions.

## Double-Buffered Simulation

`Simulation.stepSimulation(c)` is the sole tick implementation. The argument `c` is the same circuit object used by the renderer, exporter, and UI.

1. Reject a reentrant tick with `c.sim.lock`, and reject a tick during `c.mutating`.
2. Copy committed output values into `previousStates` with `snapshotCurrentStates()`.
3. Resolve each input through `inputDrivers`, `wires`, and `previousStates.get(wire.from.pinId)`.
4. Use `buildNextStates()` to evaluate every gate and source into the separate `nextStates` Map. No current output or wire is changed during evaluation.
5. Check the graph revision and the execution budget before commit.
6. `commitNextStates()` swaps the completed buffer into `c.sim.currentStates`, advances the tick, and updates node output values.
7. `Graph.updateWireSignals()` derives output pins, wires, and destination input pins from the newly committed outputs.
8. `Graph.updateLEDStates()` derives LEDs from those new input-pin values. LEDs are commit-stage observers, not extra delayed gates.
9. Record transitions, the deterministic state signature, the diagnostic trace, and the timing sample. Rendering happens after the function returns.

No gate recursively asks another gate for its value. Every gate in one tick reads one consistent previous-state snapshot, independent of node iteration order.

### Propagation Policy

A toggle modifies `node.state.input`, not its committed output pin. The next tick commits that source; a following tick lets its downstream gate respond. This is a deliberate synchronous source model, not an instant combinational settle operation.

For a newly changed Half Adder input, two steps are enough to commit the source and then the XOR/AND outputs. From a freshly changed SR-Latch Set or Reset input, allow three steps: source commit, first NOR response, second NOR response.

### Reset Policy

Reset pauses playback and preserves external toggle settings. Toggle outputs are initialized from those settings. Gate and clock outputs return to `sim.initialStates`, including the SR-Latch's complementary seeds. The counter, diagnostic trace, transitions, timing samples, and signature history are cleared. Wires, input pins, and LEDs are then derived from the reset committed outputs.

### Stability And Safety

Output pin IDs are sorted into `signatureOrder`, so signatures do not depend on gate evaluation order. Clock phase is included; a clock waiting between flips is not falsely classified as stable.

An identical consecutive signature is STABLE. A repeated non-consecutive signature is OSCILLATING, with the measured period. Up to 256 signatures are retained. This is bounded recent-cycle detection, not a proof that every possible longer-period circuit will be classified.

The SR-Latch's committed S=1, R=1 condition overrides a stable/periodic classification with INVALID. The monitor also warns immediately about that external input combination while it is pending.

The engine limits a circuit to 256 nodes and 1,024 wires and checks a 60 ms evaluation budget before committing. It also refuses to overflow JavaScript's safe integer tick counter. A failed evaluation reports ERROR without incrementing the committed counter. Oscillation itself is not an exception and can continue safely under scheduled playback.

`Scheduler` owns one `timerId`. Run is idempotent. Pause clears the timer and changes `generation`. Speed changes cancel and reschedule one timer; stale callbacks cannot discard the new timer handle. There are no catch-up loops and at most one simulation tick per scheduler callback. Step pauses the scheduler before executing exactly one tick. Hidden tabs pause playback.

## Presets

### Half Adder

`Presets.halfAdder()` creates six actual components and six actual wires. A and B each fan out to XOR and AND. XOR drives SUM; AND drives CARRY.

| A | B | SUM | CARRY |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

### SR-Latch

`Presets.srLatch()` creates input sources R and S, two NOR gates, and two LED observers. The gate named Q receives R and Q-bar. The gate named Q-bar receives S and Q. Output seeds are Q=0 and Q-bar=1, so S=R=0 is a valid initial HOLD state.

`getLatchInfo(c)` reads these gate outputs and the actual input states. It also verifies the four expected NOR input connections before interpreting the graph as a latch. Rewiring that topology reports MODIFIED instead of pretending the original latch still exists.

| S | R | Settled behavior |
| --- | --- | --- |
| 0 | 0 | HOLD the existing complementary state |
| 1 | 0 | SET: Q=1, Q-bar=0 |
| 0 | 1 | RESET: Q=0, Q-bar=1 |
| 1 | 1 | INVALID: both outputs settle to 0 |

These are settled behaviors, not a claim that gate feedback settles in a single synchronous tick. Deassert the active input after setting or resetting, then step again to observe stored HOLD. Releasing both forbidden inputs together can produce a period-two cycle in this model; assert just one input to recover.

## Technical Question 01

**Walk through two actual SR-Latch ticks. What breaks if wires are updated directly instead of using the second buffer?**

In `Simulation.stepSimulation(c)`, the variables are `previousStates`, `nextStates`, `reads`, `previousSignature`, and `nextSignature`. `resolveInputValues()` uses `c.inputDrivers`, the corresponding `wire`, and `previousStates.get(wire.from.pinId)`. The role IDs are in `c.preset.roles.S`, `.R`, `.Q`, and `.QBAR`; their output pin IDs come from the corresponding node's `outputPinIds[0]`.

Start with the actual preset: committed S=0, R=0, Q=0, Q-bar=1. `Graph.toggleInput(c, roles.S, 1)` changes only the external setting. Tick 1 commits S=1 while both NOR gates still read old S=0, so Q=0 and Q-bar=1 remain. Now consider the next two ticks:

| Actual buffer/read | Tick 2 | Tick 3 |
| --- | --- | --- |
| `previousStates`: S, R, Q, Q-bar | 1, 0, 0, 1 | 1, 0, 0, 0 |
| Q input read `[R, Q-bar]` | `[0, 1]` | `[0, 0]` |
| Q's `Logic.evaluateNOR()` result | 0 | 1 |
| Q-bar input read `[S, Q]` | `[1, 0]` | `[1, 0]` |
| Q-bar's `Logic.evaluateNOR()` result | 0 | 0 |
| `nextStates`: S, R, Q, Q-bar | 1, 0, 0, 0 | 1, 0, 1, 0 |
| Committed Q / Q-bar wires and LEDs | 0 / 0 | 1 / 0 |

At tick 2, Q does not see Q-bar's newly evaluated 0. That value exists only in `nextStates` until `commitNextStates()` runs after the entire evaluation loop. At tick 3, the previous snapshot contains Q-bar=0, allowing Q to become 1.

`commitNextStates()` stores the old committed Map as `oldStates`, installs the completed Map as `c.sim.currentStates`, keeps the old Map as the other buffer, increments `c.sim.tick`, and updates outputs. It then calls `Graph.updateWireSignals()` and `Graph.updateLEDStates()`. The right-hand LEDs and all wire colors therefore reflect the committed numerical values in the last table row, not a hardcoded latch display.

An important implementation-specific distinction: changing **only** `wire.value` prematurely would not currently change gate evaluation, because `resolveInputValues()` does not read `wire.value`. It would instead make displayed wires and pin/LED observers inconsistent with the authoritative committed buffer. To create the usual in-place simulation bug, one would also have to replace snapshot reads with those mutable wire values, or mutate the Map used for reads.

That broken replacement would make evaluation order observable. For example, reset an already-set latch with committed S=0, R=1, Q=1, Q-bar=0. The correct next buffer is Q=0, Q-bar=0 because Q-bar must still read old Q=1; only the following tick becomes Q=0, Q-bar=1. If Q is evaluated first and immediately publishes its new 0 into a mutable wire that Q-bar reads in the same loop, Q-bar becomes 1 a tick too early. Reversing node order changes the result again. Similarly, from forbidden-release state S=R=Q=Q-bar=0, correct simultaneous equations produce Q=Q-bar=1; in-place evaluation can spuriously choose one complementary state instead. The separate snapshot and next buffer prevent both errors.

## Technical Question 02

**Delete a gate with three wires. What is cleaned up, and how do new IDs avoid imported IDs?**

For an AND gate with two incoming wires and one outgoing LED wire, the actual path is:

1. `App.deleteSelection()` identifies the selected node ID, cancels the preview, and calls `App.edit()`.
2. `App.edit()` cancels an incomplete drag, pauses `scheduler`, serializes the before-state for Undo, and sets `circuit.mutating=true`.
3. `Graph.deleteNode(c, id)` obtains `node` directly from `c.nodes`. It builds the local `connected` Set by looking up each `inputPinIds` entry in `c.inputDrivers` and each `outputPinIds` entry in `c.outgoing`. There is no DOM connectivity scan.
4. Each of the three IDs goes through `Graph.deleteWire(c, wireId, false)`. This removes the wire from `c.wires`, removes its destination from `c.inputDrivers`, removes its ID from the source pin's outgoing Set, and clears the destination pin's value. The `false` argument defers the final derived-signal refresh until cleanup finishes.
5. Every gate input/output pin is deleted from `c.pins`, `c.inputDrivers`, and `c.outgoing`. Its entries in `c.sim.currentStates`, `c.sim.nextStates`, and `c.sim.initialStates` are deleted as well.
6. The node is removed from `c.nodes`. If it was a named preset role, that preset metadata is cleared. `Graph.invalidate(c)` invalidates the signature order, clears recent signatures/seen states, clears the obsolete diagnostic trace and timing capture, removes old periodic/error status, and advances the graph revision. Transitions referring to that deleted node are filtered out.
7. `Graph.refreshSignals(c)` derives remaining wires and input pins and updates LEDs. The now-undriven LED reads 0. `wasMutating` restores the enclosing mutation state safely.
8. `App.edit()` validates the resulting graph, ends the mutation, records Undo, and calls the renderer. `Renderer.renderWorkspace()` removes all three wire SVG groups and their element records. `removeNodeRecord()` removes the gate SVG group and each of its entries from `Renderer.pins`. No old path remains on screen. Selection, inspector, counts, and persistence status update from the cleaned model.
9. Autosave is scheduled after the committed operation, not during pointer movement. Playback is paused, `sim.lock` blocks any attempted reentrant mutation, and the next requested tick builds a fresh snapshot from the remaining graph.

IDs use `Graph.generateUniqueId(c, prefix)`. It calls `crypto.randomUUID()` where available, prefixes the result for readability, and uses a `do...while` check against `c.usedIds`. A collision is regenerated before the ID is reserved; 32 unsuccessful attempts produce an explicit error rather than an unbounded allocation loop. A native `crypto.getRandomValues()` UUID-v4 fallback supports contexts where `randomUUID()` is unavailable. No ID is derived from node counts or positions.

During `Serialization.validateImport()`, local `register(id)` validates and adds the circuit ID and every imported node, pin, and wire ID to the candidate's complete `usedIds` registry. Duplicate IDs are rejected across entity categories, not only within nodes. The validated candidate replaces the active graph only after all checks pass. Placing a new gate then generates one new node ID and its stable pin IDs against that imported registry. Within a live graph, deleted IDs remain reserved too; retaining them avoids accidental reuse by stale interaction references.

## JSON Schema And Validation

`Serialization.serializeCircuit()` emits format `GATECRAFT_CIRCUIT`, schema version `1`, and the following fields:

| Field | Contents |
| --- | --- |
| `metadata` | `id`, `name`, `createdAt`, `updatedAt` |
| `nodes` | Full component data and stable pin ID arrays |
| `pins` | All pin definitions and committed values |
| `wires` | Stable IDs, explicit source/destination references, current values |
| `simulation` | `tick`, `states`, `initialStates`, and diagnostic `kind` |
| `view` | `zoom`, `panX`, `panY` |
| `preset` | Optional type and actual component-role IDs |

Maps become arrays or JSON objects. No DOM references, listeners, functions, active timer handles, pointer capture, drag state, or wire preview are serialized.

Export pauses playback, cancels incomplete interactions, serializes one committed state, creates a JSON Blob and object URL, starts a meaningful `gatecraft-<circuit-name>.json` download, and revokes the URL after the download has been initiated.

Import accepts the file picker or a file dropped on the board. Files larger than 2 MB are rejected before reading. `parseCircuit()` checks UTF-8 Blob size, catches malformed JSON, and delegates to `validateImport()`.

Validation checks the format/version, metadata, graph size, component types, globally unique IDs, finite bounded grid-aligned positions, exact component dimensions, expected pin counts/ownership/indexes, binary states, valid tick/last-change counters, clock intervals, wire endpoint ownership and direction, self-connections, input-driver uniqueness, viewport bounds, and preset references. It also checks that saved output pins, wires, input pins, and LEDs agree with the committed source buffer. Imported display states cannot contradict the circuit's actual connectivity.

All validation constructs a separate candidate. Invalid files cannot partially replace the live graph. Import restores numerical state, tick, IDs, and view, but starts paused with fresh stability-signature history and engine classification READY. It does not trust a saved RUNNING label or restart a timer.

## Autosave And Restoration

The circuit key is `gatecraft.circuit.v1`; preferences use `gatecraft.preferences.v1`. Edits and view changes are debounced for 750 ms. Continuous ticks schedule a bounded-rate save without indefinitely postponing it. A save that encounters an active pointer interaction is deferred until the interaction commits or cancels.

The header distinguishes unsaved changes, saving, saved, disabled autosave, and actual storage failure. A failed `localStorage.setItem()` never reports success. Quota/private-mode failures show an error and recommend JSON export. Repeated automatic failures do not create endless toasts.

Startup uses exactly the validated import path for saved data. Corrupt or unsupported saved data produces a warning and a usable demonstration circuit; the stored value is not silently overwritten until an edit or explicit save occurs. Settings includes **Save circuit now** and **Restore last save**. Refresh restoration uses the same node/pin IDs, state, tick, and camera. A real refresh test remains part of the manual browser checklist.

## Inspector And Diagnostics

The contextual inspector shows stable component/wire identity, labels, position, inputs/outputs, connected wires, live bits, truth tables, last output-change ticks, source input controls, and clock intervals. The latch monitor appears near the top when that preset is selected. Gate truth tables highlight the last sampled input row, while live pins show the newly committed wire state; these can intentionally differ by one tick. When no tick trace exists after a graph change or import, the table highlights current live inputs and the sampled-input field explicitly says **Not evaluated**.

The bottom console includes Run, Pause, Step, Reset, six tick speeds, a committed counter, engine classification, elapsed tick time, recent real events, and a collapse/expand control. Transport RUNNING/PAUSED is kept distinct from the engine's stable/periodic/invalid classification.

Simulation Internals displays the actual `sim.trace.previousStates`, per-node `reads`, `trace.nextStates`, commit tick, wire updates, LED updates, and state signature. Nothing is replaced with a canned example.

The timing diagram reads up to 32 displayed ticks from a 64-sample buffer. It can show any component output or wire, including toggles, clocks, gate outputs, and LEDs. Input changes preserve capture so their committed edges remain visible. Structural changes restart capture to prevent dangling signal references.

The field guide explains binary logic, gate expressions, wiring, synchronous propagation, the double buffer, latch operation, instability, and the reset policy.

## Optional Analysis And History

The truth-table tool uses an iterative Kahn topological sort to reject cyclic graphs, rejects clocks, limits analysis to 8 toggle inputs and 16 LED outputs, and caps work at 3,000,000 component evaluations. Each combination is evaluated on an isolated validated clone using the actual engine, with enough ticks for the graph depth. It yields between combinations and offers a CSV download. It never claims an exhaustive stateless truth table for a feedback circuit.

Undo/Redo stores up to 40 complete graph-edit transactions, including connected references and committed/external input state. It covers placement, wiring, deletion, labels, input changes, drag groups, preset replacement, and imports. A simulation tick is not itself an undo transaction. Undoing an older edit restores its saved tick/state snapshot as well as the graph.

## Keyboard And Accessibility

| Action | Shortcut |
| --- | --- |
| Save locally | Ctrl/Cmd+S |
| Import / export JSON | Ctrl/Cmd+O / Ctrl/Cmd+E |
| Undo / redo | Ctrl/Cmd+Z / Ctrl/Cmd+Shift+Z, or Ctrl/Cmd+Y |
| Delete selection | Delete or Backspace |
| Single Step | S |
| Cancel preview / interaction | Escape |
| Pan | Hold Space, select Hand, or drag empty canvas |
| Select / Hand tool | V / H |
| Zoom | Wheel, +, or - |
| Fit / reset camera | F / 0 |
| Find a component | / |
| Activate a focused node/pin/wire | Enter or Space |
| Move a focused component | Arrow keys, one grid unit |

Text inputs, select controls, contenteditable elements, and open dialogs are excluded from unrelated global shortcuts. Controls have accessible names and visible focus states. SVG components and pins can be reached by keyboard. The inspector becomes a toggled overlay on narrow screens, and the library reduces to named icon controls on phones. Pointer cancellation restores a drag safely. CSS respects `prefers-reduced-motion`.

## Native Tests

Open the terminal icon, choose **Self-tests**, and press **Run native tests**. Alternatively open `index.html?tests=1` on the chosen static host. The screen begins with **not yet run**, and only shows PASS/FAIL after executing each actual function.

The same runner is available as `GateCraft.Tests.run()`; its returned result array contains each name, pass/fail, duration, and any failure message. `GateCraft.App.runTests()` runs it with the visible diagnostics UI.

| Check | Production behavior exercised |
| --- | --- |
| 01 | All seven required types plus Clock creation and expected pins |
| 02 | Unique component, pin, wire, and circuit identities and registry membership |
| 03 | Grid placement and translated/scaled pointer conversion |
| 04 | Actual PointerEvent dragging/cancellation and SVG wire updates |
| 05 | Valid connection creation and connection indexes |
| 06 | Wrong directions, duplicate/multiple drivers, self-connections, missing endpoints |
| 07 | Individual wire deletion, driver cleanup, rendering record removal |
| 08 | Three-wire gate deletion, pins, all signal buffers, indexes, SVG records |
| 09 | AND truth table |
| 10 | OR truth table |
| 11 | NOT truth table |
| 12 | XOR truth table |
| 13 | NOR truth table |
| 14 | All Half Adder combinations through its real preset and engine |
| 15 | Gate-chain double buffering under opposite iteration orders |
| 16 | 100 finite synchronous ticks through actual feedback |
| 17 | Complementary SR-Latch initialization and stable hold |
| 18 | SR-Latch Set |
| 19 | SR-Latch Reset after Set |
| 20 | Hold both stored complementary states |
| 21 | Invalid simultaneous Set/Reset, both outputs LOW, INVALID classification |
| 22 | Period-two feedback detection and phase-aware Clock classification |
| 23 | One committed step and tick/mutation locks |
| 24 | Idempotent Run and timer cancellation on Pause |
| 25 | Speed rescheduling without duplicate timers; stale callback rejection |
| 26 | Complete versioned JSON serialization |
| 27 | Reconstruction of a saved active latch state |
| 28 | Malformed JSON and invalid schema rejection without replacing the original |
| 29 | New gates and pins after import use the complete imported-ID registry |
| 30 | Dangling imported wire and duplicate driver rejection |
| 31 | Real localStorage write/read/validation using a separate temporary key |
| 32 | Three-wire deletion between safely paused/resumed scheduled ticks |
| 33 | Combined graph editing, state changes, rendering, scheduler, deletion, round trip, and new IDs |

Scheduler tests use the actual `Scheduler` with deterministic fake native timer hooks rather than wall-clock sleeps. Rendering tests create and remove a hidden real SVG fixture. Test circuits are isolated from the active workspace. Check 31 exercises real storage but does not pretend to perform an actual browser refresh.

**Recorded result in this authoring environment: not executed.** There is no fabricated pass count. Pointer hardware behavior, real-time scheduling, downloads, actual refresh restoration, and browser console inspection still need manual execution.

## Manual Acceptance

1. Open the application at desktop and phone widths. Confirm the grid, component library, controls, and inspector are usable.
2. Create a new circuit, place every mandatory type, drag at several zoom levels, pan, fit, and reset the camera. Cancel a drag and a wire preview.
3. Wire real gates. Try every invalid direction, duplicate driver, and missing endpoint case. Delete one wire and a gate with three attached wires.
4. Run all four Half Adder combinations. Observe source commit followed by the gate response, not an instant hidden settle loop.
5. Load SR-Latch, verify Q=0/Q-bar=1, then Set, Hold, Reset, Hold. Observe intermediate states across ticks. Assert S=R=1 and check INVALID, then recover with just one input asserted.
6. Run a periodic feedback circuit at all six speeds. Repeatedly press Run, Pause, and Step. Check exactly one tick per Step, no tick after Pause, and no duplicated scheduler.
7. Change inputs during playback, inspect real previous/next buffers, and view their timing edges. Remove a connected component during playback and step again.
8. Export, clear, import, and place another gate. Verify the graph, pin IDs, state, camera, and new ID uniqueness. Reject a malformed or multiple-driver import while preserving the board.
9. Save locally, reload the actual browser tab, and verify restoration. Test unavailable/quota-limited storage and corrupted persisted data.
10. Execute all native checks and inspect the browser console. Record actual browser/version/results, not an assumed passing score.

## Screenshot Capture

No screenshots are included because none could be genuinely captured through the available authoring tools. No stock images, fabricated app screenshots, or broken image placeholders have been substituted.

Capture these from the running application before a competition submission:

| Required capture | How to obtain it |
| --- | --- |
| Complete workspace | Fresh desktop workspace at approximately 1440 x 900 |
| Half Adder | Load the editable preset, change inputs, and step to a settled state |
| SR-Latch | Show both cross-coupled NOR gates and the live latch monitor |
| HIGH signal | Show a committed green wire, HIGH pin, and ON LED |
| LOW signal | Show a committed gray wire, LOW pin, and OFF LED |
| Simulation diagnostics | Open a real tick with its previous snapshot, next buffer, and committed updates |
| JSON export/import | Record an actual export file and the successful imported graph/event message |

## Browser And Deployment

Target current Chrome, Edge, Firefox, and Safari with SVG2, Pointer Events, `ResizeObserver`, native dialogs, ES2022 `Object.hasOwn`, Maps/Sets, `File.text()`, Blob/URL APIs, and localStorage. These are compatibility targets, not a claim that a browser matrix was executed here.

Upload `index.html` and optionally `README.md` to a static host such as GitHub Pages, Cloudflare Pages, Netlify, or an existing static server. Use the repository root as the publish directory and do not specify a build command. Google Fonts and the host-required CSS CDN need network access for those external resources; the custom styles, SVG, graph, and engine are embedded and have no backend dependency.

This is a binary synchronous educational simulator, not an analog electronics solver. It intentionally does not model electrical voltage, propagation-time delays below one tick, unknown/X values, multi-driver buses, analog metastability, or automatic optimal wire routing.