# BuddyClaw

A hyper-realistic browser-based claw machine game built with Three.js r128 and cannon.js 0.6.2. No build step — both libraries load from the cdnjs CDN via plain `<script>` tags. The entire project lives in a single file: `index.html`.

---

## File Structure

```
buddyclaw-club/
├── index.html   ← entire game (HTML + CSS + JS)
└── cannon.js    ← vendored cannon.js source (reference only; the game loads the CDN build)
```

No package.json, no bundler.

---

## Getting Started

Serve the project locally with Python 3:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

> A local server is needed because the game loads Three.js and cannon.js from a CDN, which requires HTTP(S) — `file://` won't work.

---

## Dependencies

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/cannon.js/0.6.2/cannon.min.js"></script>
```

- **Three.js r128** — rendering, shadows, geometry (global `THREE`)
- **cannon.js 0.6.2** — rigid body physics, compound shapes, contact materials (global `CANNON`)
- Camera orbit is a hand-rolled pointer-drag handler (no OrbitControls import)

---

## Controls

| Input | Action |
|-------|--------|
| Arrow keys / WASD | Move claw carrier (IDLE phase only; carrier has inertia) |
| Space | Drop claw and attempt grab |
| P | Add a new prize (drops from top) |
| T | Toggle dark/light theme |
| R | Reset all prizes, claw, and score |
| Mouse drag | Orbit camera |

---

## World Constants

```javascript
const CAB = { w: 10, h: 7.0, d: 10 }        // Cabinet dimensions (world units)
const FLOOR_Y = -2.5                         // Y of floor
const RAIL_Y  = 4.1                          // Y of carrier rail (cable anchor height)
const REST_LEN = 0.8                         // Cable paid out when docked at the rail
const BOTTOM_Y = FLOOR_Y + 1.72              // Claw body's lowest point (see prong-arc note)
const MAX_LEN = RAIL_Y - BOTTOM_Y + 0.6      // ≈ 5.48 — travel + 0.6 settle slack at the bottom
const CLAW_SPD = 2.4                         // Carrier speed target in world units / sec
const CAR_ACCEL = 6.4                        // Motor acceleration limit (u/s²)
const CAR_DECEL = 9.8                        // Motor braking limit (u/s²)
const CAR_JERK = 15.0                        // Command slew limit (u/s²) for smooth reversals
const DROP_SPD = 4.6                         // Winch payout / reel speed (u/s)
const DROP_ACC = 7.5                         // Winch spin-up accel (u/s²), kept below g to avoid false slack
const DROP_START_DELAY = 0.03                // Brief startup lag before descent
const RISE_START_DELAY = 0.04                // Brief startup lag before lift
const K_CABLE = 1450                         // Cable stiffness — lower static sag and minimal stretch
const D_CABLE = 84                           // Cable radial damping
const SWING_DAMP = 3.9                       // Tangential damping — heavy, self-settling swing
const T_MAX = 170                            // Winch stall force in N
const GRIP_DEC = 0.0022                      // Swing-shake grip loss factor
const PAYOUT_EVERY = 10                      // Every Nth play is a full-strength bonus play (counter, not dice)
const CARRY_STEP = 0.02                      // Voltage step-down rate to the carry level at the top
const CARRIER_EDGE_MARGIN = 1.20             // Max rail inset from cabinet wall (prevents wall snagging)
const CARRIER_LIMIT_EPS = 1e-4               // Rail edge epsilon for axis anti-stall handling
const CARRIER_SOFT_EDGE_BAND = 0.40          // Edge slowdown band for smooth axis movement at rail limits
const PRIZE_SPAWN_MARGIN = 1.00              // Spawn inset matched to reachable envelope
const DROP_ZONE = { x: -(CAB.w/2 - 1.8), z: (CAB.d/2 - 1.8) }  // Bottom-left corner zone
const CHUTE = { holeHalfX: 1.44, holeHalfZ: 1.44, shaftDepth: 2.35, binHeight: 0.86 }
const PRIZE_N = 16                           // Prizes on reset/spawn
```

**Prong-arc gotcha**: the prong-tip arc is DEEPEST mid-sweep (≈1.66 below the housing at
openT ≈ 0.79 including tip radius), NOT when fully closed (≈1.6). `BOTTOM_Y` must clear the
arc bottom — with less clearance the tips graze the floor mid-close, the solid stall freezes
all four prongs at 0.79, and nothing can ever be clamped at full extension.

### Physics World

```javascript
world.gravity = new CANNON.Vec3(0, -9.81, 0)
world.broadphase = new CANNON.SAPBroadphase(world)
world.allowSleep = true
world.solver.iterations = 20
world.solver.tolerance = 0.0005
```

Physics step: `world.step(1/120, dt, 8)` — 120 Hz fixed timestep, up to 8 substeps.

Two contact materials:

```javascript
// prize↔prize / prize↔walls
new CANNON.ContactMaterial(pmat, pmat, {
  friction: 0.62, restitution: 0.06,
  contactEquationStiffness: 1e7, contactEquationRelaxation: 4,
  frictionEquationStiffness: 5e6, frictionEquationRelaxation: 4
})
// claw↔prize (and claw↔fence/floor) — friction is MUTATED AT RUNTIME by grip power.
// Keep the base MODERATE: the prong cage geometry does the holding. High friction turns
// a prong wedged against a floor-seated prize into a cam lock stronger than the winch.
const clawPrizeCM = new CANNON.ContactMaterial(clawPhysMat, pmat, {
  friction: 1.2, restitution: 0.03,
  contactEquationStiffness: 1e7, contactEquationRelaxation: 4,
  frictionEquationStiffness: 5e6, frictionEquationRelaxation: 4
})
```

---

## Cable / Pendulum Physics

The claw hangs from a **tension-only cable**, not a positional spring. Each frame, `applyCable()`:

1. Measures the distance `dist` from the anchor `(carrierX, RAIL_Y, carrierZ)` to the claw body.
2. Computes `stretch = dist − cs.cableLen` (`cs.cableLen` = rope currently paid out by the winch).
3. If `stretch ≤ 0` the cable is **slack** and exerts no force at all — the claw free-falls or rests on the pile.
4. If taut, applies tension `T = clamp(K_CABLE·stretch + D_CABLE·v_radial, 0, cs.tCap)` along the cable toward the anchor, plus `SWING_DAMP` against the tangential velocity. `cs.tCap` normally equals `T_MAX`.
5. `applyLateralStabilizer()` applies phase-dependent lateral spring+damping (drop/grab/lift strongest) to model guide/pulley friction and keep winch motion nearly vertical.

Consequences:

- **True pendulum**: lateral dynamics come from gravity, so the swing period follows √(L/g). Short cable at the rail → quick sways; fully paid out → slow, lazy arcs.
- **Cables can't push**: the claw can rest on the pile with slack rope, exactly like a real machine.
- **Winch stall**: `T_MAX = 160 N` means a snagged claw stalls the motor instead of storing explosive spring energy. Do not remove this cap — without it a claw hooked on machine structure accumulates huge stretch and launches when it breaks free. But T_MAX must also stay **above peak swing tension** (≈3·m·g ≈ 88 N): if the cap saturates during a hard swing the cable visibly stretches, because the spring cannot supply the centripetal force.
- **Motor strain escalation**: while the overload relief is active (see RISING), `cs.tCap` grows by 2 N/frame up to 600 N. A claw buried in a compacted pile can jam in an equilibrium that exactly balances `T_MAX` forever — opening the prongs alone does not break granular jams.
- Static sag when hanging: `m·g/K = 29.4/1200 ≈ 0.025` — visually taut.

`applyCable()` must run **before** `world.step()` every frame. It also records `cs.cableSlack` for the landing detector.

### Hard Y Clamps (after `world.step()`)

```javascript
if (clawBody.position.y > RAIL_Y)   { y = RAIL_Y;   vy = min(vy, 0) }
if (clawBody.position.y < BOTTOM_Y) { y = BOTTOM_Y; vy = max(vy, 0) }
```

---

## Claw Body (Compound Collider)

```javascript
const clawBody = new CANNON.Body({ mass: 3.0, material: clawPhysMat });
clawBody.addShape(new CANNON.Box(new CANNON.Vec3(0.425, 0.225, 0.425)));   // housing
clawBody.addShape(new CANNON.Sphere(0.35), new CANNON.Vec3(0, -0.3, 0));   // collar
// 4 prongs × (tip Sphere 0.06 + hook Box + arm Box), each shape tagged shape.prongIdx = i
clawBody.fixedRotation = true;
```

The prong shapes are **kinematically animated**: `setProngs(openT)` recomputes `shapeOffsets` / `shapeOrientations` every frame from the visual prong pose (`openT` 1 = splayed, 0 = closed). The prongs are therefore infinitely strong — which is why closing must **stall on contact** (see Grabbing below). Closed prong tips reach ≈ 1.6 units below the housing center.

---

## State Machine

The `cs` object drives the game. Key fields: `carrierX/Z`, `carVX/VZ` (carrier inertia), `cableLen`, `cableSlack`, `dropVel`, `slackFrames`, `phase`, `openT[4]`, `heldPrize`, `gripPower`, `gripFloor`, `strongPlay`, `score`.

| State | Winch | Carrier | Description |
|-------|-------|---------|-------------|
| `IDLE` | `cableLen = REST_LEN` | Player via motor model (`CAR_JERK`, `CAR_ACCEL`, `CAR_DECEL`) | Claw docked near rail; grip reset to full |
| `DROPPING` | Startup delay, then pays out at `dropVel` (ramps by `DROP_ACC` to `DROP_SPD`) | Braked to zero | Claw descends under gravity with strong lateral stabilization |
| `GRABBING` | Hold | Braked to zero | Linked prong close-drive + per-prong contact stall; time fallback |
| `RISING` | Startup delay, then reels in at `riseVel` (ramps to `DROP_SPD`); reel-hold at stretch > 0.2 | Vertical-first; auto-drive only when a prize is actually held | Grip decay + prong give + overload relief |
| `DELIVERING` | Hold at `REST_LEN` | Auto-drives to drop zone | Grip decay continues; settle-wait before release |
| `RELEASING` | Hold | Braked to zero | Prongs open at fixed speed; prize falls |

Transitions:

```
IDLE → DROPPING       Space
DROPPING → GRABBING   landed (see below) OR cableLen == MAX_LEN for 25 frames
GRABBING → RISING     all prongs closed-or-stalled after short dwell OR grabTimer (~2.8 s) expires
RISING → DELIVERING   cable reeled to REST_LEN AND (claw y > RAIL_Y−REST_LEN−0.4 OR riseWait > 150) — if heldPrize
RISING → RELEASING    same top condition, no heldPrize (open and return at drop position)
DELIVERING → RELEASING  carrier at DROP_ZONE AND claw settled (swing < 0.25, speed² < 0.04) OR 240-frame timeout
RELEASING → IDLE      prongs fully open (heldPrize cleared)
```

### Landing Detection (DROPPING → GRABBING)

Because `DROP_ACC < g` (u/s²), the claw falls faster than the winch unspools in free air, so the cable remains taut unless it is truly supported. Landing = support contact + slack:

```javascript
supported = upward contact on the lower basket region of the claw
cs.slackFrames = (supported && cs.cableSlack > 0.12) ? cs.slackFrames + 1 : 0;
if (cs.slackFrames >= 3) → GRABBING
```

- **Support contact is the ground truth**: side-brushes against a taller neighbor do not count as landing, so the claw no longer grabs early at the wrong height.
- The slack requirement gives a little limp-settle into the pile after first touch, so prizes end up inside the prong cage.
- The `cableLen == MAX_LEN` fallback covers bottoming out on the hard clamp over empty floor (no contact there — the clamp is not a physics body).
- The `riseWait > 150` grace in RISING exists because a claw hooked on the fence/pile may never reach the top; the cycle must not stall.

### Grabbing: Per-Prong Closing

```javascript
grabDrive -= PRONG_CLOSE_SPD * dt;   // shared ring-drive target for all prongs
if (solidClamp[i])      { /* hard stall — motor cannot push through a static body */ }
else if (prizeClamp[i]) { if (depth[i] < 0.04) openT[i] = max(grabDrive, openT[i] - PRONG_CONTACT_CLOSE_SPD * dt); }
else                    { openT[i] = max(grabDrive, openT[i] - PRONG_CLOSE_SPD * dt); }
openT[i] = mix(openT[i], average(openT[]), 0.14);  // linked mechanism feel
```

Current squeeze depth cap is tighter (`depth < 0.018`) and if any prong is blocked by static geometry, prize-clamping prongs relax slightly to avoid crushing a grabbed prize into cabinet walls.

`scanProngContacts()` classifies each prong's contacts by the other body's mass: prize (`mass > 0`) vs static (floor/fence), counting only contacts whose normal points inward or vertically (`dot(n, r_horizontal) < 0.2`). For prize contacts it also measures the deepest overlap along the contact normal (`depth[i]`).

- **Static bodies: hard stall.** The prong shapes are kinematic — closing into the fence welds the claw in place via penetration friction. Symptom: claw pinned with huge cable stretch and `vy = 0.00`.
- **Prizes: depth-limited squeeze.** The prong keeps closing only while barely touching (overlap < 0.018), so it visually respects the prize surface. A movable prize yields and gets scooped inward — overlap stays small, the prong keeps traveling; a prize that cannot move stalls the prong at a firm, invisible press. Anti-crush relaxation prevents opposite fingers from forcing a trapped prize into walls.

### Rising: Overload Relief

```javascript
wedged = stretch > 0.18 && |v|² < 0.01 for 60 frames, OR riseFrames > 300
if (wedged) { openT[i] += 0.004 (all prongs); cs.tCap += 2 (max 600) }
```

A cam-locked or pile-jammed claw yields its prongs open (real claw fingers are spring-loaded) while the motor strains progressively harder. The `riseFrames` backstop matters: a swinging-but-stuck claw never satisfies the stillness test, and the reel-hold means RISING cannot time out on its own.

---

## Grip System (Real Physics + Grip Power)

There is no kinematic attachment. A grabbed prize is held purely by prong geometry + contact friction. On top of that sits the **grip power** model, which mirrors real operator boards' two-voltage clamp control: STRONG voltage while the claw is down (grab + lift), stepped down to a LOW carry voltage once the claw reaches the top and travels (see e.g. VEVOR / CandyMachines operator settings).

### At grab end (`beginTransport()`)

```javascript
cs.heldPrize  = detectHeldPrize();               // prize inside the basket volume
cs.gripPower  = 1.0;
cs.playsSinceWin++;                              // real boards run a payout COUNTER, not a dice roll
cs.strongPlay = cs.playsSinceWin >= PAYOUT_EVERY; // every Nth play is the bonus play
cs.gripFloor  = cs.strongPlay ? 0.85 : 0.15 + Math.random() * 0.25;
clawBody.velocity.x/z += (Math.random() − 0.5) * 0.10;  // mild winch-engage motor kick
```

`cs.playsSinceWin` resets whenever a prize is actually scored (`checkDropZone`) and on R-reset.

`detectHeldPrize()` / `inBasket(p)`: prize center within 0.65 horizontal of the claw and 0.3–1.85 **below** the housing center. Contact-normal-based detection is unreliable for loosely cradled prizes. The window extends below the closed tips (≈1.6) because a deep-seated large prize has its center below them while its upper half is still inside the cage; false floor pickups are culled by the in-flight validation (they can't follow the claw up).

### Every frame of RISING / DELIVERING (`updateGripTransport()`)

```javascript
// two-voltage profile: strong while lifting (only swing-shake erodes it),
// stepped down to the play's carry level once the claw is at the top
const shake = GRIP_DEC * swing * 3;
const atTop = clawBody.position.y > RAIL_Y − REST_LEN − 0.7;
cs.gripPower = max(cs.gripFloor, cs.gripPower − shake − (atTop ? CARRY_STEP : 0));
// friction fades with the square of grip power
clawPrizeCM.friction = 0.3 + 1.2 * gripPower²;
// overloaded prongs physically relax open → prize slides out under gravity
const need = heldPrize.mass / 0.40;              // 0.3–1.0 (mass range 0.12–0.40 kg)
if (need > gripPower)
  prize-clamping prongs: openT[i] += 0.010 * (need − gripPower)   // capped at 0.65
```

Weak plays therefore **lift cleanly and drop the prize mid-travel** to the chute — the characteristic real-machine heartbreak (not mid-lift, which real machines rarely do). Bonus plays carry at 0.85 and almost always deliver. Light prizes can survive even weak plays.

### Held validation / SLIP

A held prize must stay inside the basket volume. If it leaves it for 20 consecutive frames:

- claw had risen > 1.0 since the grab and held > 40 frames → real slip → `flashSlip()` ("SLIP!")
- otherwise → silent drop (it was a floor prize that never actually came along)

`IDLE` resets `gripPower = 1` and `clawPrizeCM.friction = 1.2`.

---

## Prize System

```javascript
const s = 0.84 + Math.random() * 0.18;           // 3x larger minimum block prize size
const style = nextPrizeStyle();                  // randomized prize family: 5 square / 5 rectangular / 5 circle variants
const mass = 0.12 + Math.random() * 0.28;        // grip needed to hold = mass / 0.40
body.linearDamping = 0.28;
body.angularDamping = 0.34;
body.sleepSpeedLimit = 0.12;
```

Prize objects in `prizes[]`: `{ mesh, body, mass }` with randomized square and rectangular families per spawn, plus a dedicated circle family; each family has five style variants and each prize gets its own randomized dimensions. Square and rectangular prizes are plain boxes with no extra appendages, while circle prizes are pure spheres. Reset spawns are lifted just above the floor by each body's actual height, start with zero linear and angular velocity, and stay axis-aligned.

Spawn positions are randomized across the reachable floor and then spawned over about 1 second on reset; they are rejected if they overlap the drop opening or its rim, and spacing checks reduce immediate overlaps.

### Drop Zone Scoring

```javascript
// score only after a prize enters the lower collection bin volume:
if (pos.y < CHUTE.binFloorY + 0.33
 && |pos.x − ZONE.x| < CHUTE.binHalfX − 0.05
 && |pos.z − ZONE.z| < CHUTE.binHalfZ − 0.05)
  → remove prize, score++, flashScore()
```

Scoring is physical and depth-gated — a released prize must pass through the floor opening (surrounded by a tall square wall lip), descend the shaft, and reach the lower bin before it counts.

---

## Visual Systems

### Pendulum Tilt

The housing tilts to hang along the **actual cable direction**:

```javascript
const t = min(atan2(horizontalSwing, RAIL_Y − clawY), 0.35);
```

Purely visual — the physics body has `fixedRotation = true`.

### Cable Mesh

Scene-level cylinder stretched between the anchor and the (tilted) housing top each frame via `setFromUnitVectors`. Must stay scene-level, not a child of `clawGroup`.

### Prongs

Four prongs 90° apart, each arm + hook + tip. `setProngs(openTArray)` accepts a per-prong array and drives both the visual pose and the physics `shapeOffsets` (see Claw Body).

### GridHelper Gotcha (r128)

Grid colors can't be changed after construction — `makeGrid(c1, c2)` recreates it on theme switch.

---

## Render Loop Order

```javascript
applyCable();               // 1. cable force + slack measurement BEFORE step
applyLateralStabilizer();   // 2. phase-dependent guide resistance
world.step(1/120, dt, 8);   // 3. physics
// hard Y clamps             4. rail ceiling / max-extension floor
tickClaw(dt);               // 5. state machine (uses world.contacts from the step)
syncVisuals();              // 6. Three.js sync (claw, tilt, cable, rails)
// prize mesh sync           7.
checkDropZone();            // 8. scoring in lower bin
updateHUD(); render();
```

---

## HUD

| Element | Content |
|---------|---------|
| `#state-label` | Phase, colored per `.state-PHASE` CSS class |
| `#pos-label` | Carrier XZ |
| `#grip-label` | `GRIP: N%` while carrying (grip power), else `——`. Strong plays are NOT revealed |
| `#score-label` | Score |
| `#score-pop` / `#slip-pop` | "+1" / "SLIP!" flashes |
| `#debug` | FPS, body count, prize count |
| `#version` | Build codename (`carry-volt`) |

---

## Known Issues and Design Decisions

| Issue | Decision |
|-------|----------|
| Claw spinning from impacts | `fixedRotation = true`; tilt is visual, from cable angle |
| Claw welded to the static fence | Prong closing hard-stalls on static-body contact (kinematic shapes must not penetrate statics) |
| Prongs freeze wide open in piles | Prize contact slows closing with linked drive; static-block anti-crush relaxes trapped fingers instead of forcing penetration |
| Prongs sink into prize bodies | Depth-limited squeeze cap tightened to ~0.018 overlap |
| Cable visibly stretches in hard swings | `T_MAX` (150) kept above peak swing tension ≈3·m·g ≈ 88 N; `K_CABLE = 1200` |
| Claw feels weightless / swings forever | Mass 3.0 kg + `SWING_DAMP = 1.6` — swing dies within a few periods |
| Prongs freeze at openT ≈ 0.79 at full depth | `BOTTOM_Y` clears the prong-tip arc's mid-sweep bottom (≈1.66), not the closed depth (≈1.6) |
| Cam lock on floor-seated prizes | Claw–prize friction kept moderate (1.2 base) + overload relief + motor strain |
| Claw jammed in a compacted pile forever | Motor strain: `tCap` escalates 2 N/frame to 600 N while relief is active |
| Snag explosion on break-free | Cable tension capped at `T_MAX = 150 N`; reel-hold caps stretch at 0.2 |
| Claw slingshots into the rail on rise | Reel-hold: winch pauses reeling while stretch > 0.2 |
| Rise jerk shakes fresh grabs loose | `riseVel` ramps from 0; motor kick reduced to ±0.15 |
| Relief drops legitimate grabs | Relief needs a full second at max stretch — pile extraction takes up to a second of stalled pulling |
| False landings from hard swings | Landing requires physical contact, not just slack |
| Claw plows through pile to the floor | Landing triggers on contact + slack — never wait for a full stop |
| Slack during normal descent | Impossible by construction: `DROP_ACC < g/60²` keeps the cable taut mid-air |
| Fence hooking during transport | Carrier travel starts only once claw y > 1.2 (rise first, then travel) |
| Claw snagged during rise stalls cycle | `riseWait > 150` grace + `riseFrames > 300` relief backstop |
| Floor prize misread as grabbed | Held prize re-validated in-flight; must follow the claw up |
| Released prize bounces out of the zone | Tall fence (0.6) + settle-wait before opening; scoring plane fixed at `FLOOR_Y + 0.53` |
| Cycle killed by reset mid-grab | R resets claw pose, cable, grip, and friction |

---

## Cabinet Physics Walls

Six static boxes (floor, ceiling, four walls) just outside the visible cabinet, plus square rim/shaft/bin walls around the drop hole. The wireframe cabinet mesh is decorative.

---

## Architecture Notes

- **Single file**: all logic in one `<script>` block in `index.html`.
- **Three.js r128 / cannon.js 0.6.2 pinned** (globals, not modules). cannon.js 0.6.2's `applyForce(force, point)` treats the point as an offset for torque — irrelevant here because the claw has `fixedRotation`.
- **cannon.js clears body forces after each internal substep** — `applyCable()`'s force only acts on the first substep of each frame. K/D/T_MAX are tuned with that in mind.
- **State mutations stay inside `tickClaw()`** (plus its helpers `beginTransport` / `updateGripTransport`).
- Physics tuning is interdependent: `DROP_ACC` vs gravity (taut-cable invariant), prong stall vs kinematic shapes, `T_MAX` vs snag energy. Re-validate the full grab cycle after touching any of them.
