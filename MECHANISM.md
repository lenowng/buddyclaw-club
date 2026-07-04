# Claw Machine Simulation — Technical Specification
### Building a hyper-realistic web-based claw machine that mirrors real hardware behavior

**Version:** 1.1 · **Date:** 04/07/2026 · *(rev: prong rigidity model, gantry motion profile, cable sway damping — all headless-validated)*
**Sources:** Manufacturer service manuals (Elaut E-Claw/IntraXion, Coastal Showtime), operator guides (CandyMachines, ClawMachines.com), industry engineering docs (LiFun, YPFuns, Funsen, Tongru, CJT), AMOA operator data, Vox/BMI Gaming manual investigation.

---

## 1. Core Architecture Principle

A real claw machine outcome = **deterministic PCB firmware** × **chaotic physics**.

```
┌─────────────────────────────────────────────────────────┐
│  PCB MODULE (pure logic, deterministic, unit-testable)  │
│  · credits & timers        · payout counter/algorithm   │
│  · game state machine      · voltage schedule per phase │
│  · sensor event handling   · operator settings          │
└──────────────────────┬──────────────────────────────────┘
                       │ commands: motor speeds, claw torque (voltage)
                       │ events:   limit switches, chute photo-eye
┌──────────────────────▼──────────────────────────────────┐
│  PHYSICS MODULE (rigid-body simulation, emergent)       │
│  · gantry (kinematic XY)   · cable (pendulum swing)     │
│  · claw prongs (hinge joints + motor torque)            │
│  · prizes (mass, CoM, friction, compliance, snag pts)   │
└─────────────────────────────────────────────────────────┘
```

The PCB decides **how much force the claw is allowed**; physics decides **whether that force wins**. Never script the outcome directly — the "slip" must emerge from friction being insufficient.

---

## 2. Game State Machine

```
IDLE ──credit──▶ AIM ──drop btn / timer expiry──▶ DESCEND
DESCEND ──lower limit OR prize contact OR 2nd btn press──▶ GRIP
GRIP ──dwell (+ optional dig time)──▶ LIFT
LIFT ──top limit switch──▶ TRAVEL_HOME
TRAVEL_HOME ──home limit switch──▶ RELEASE
RELEASE ──claw open──▶ SETTLE (0.5–1.5 s)
SETTLE ──chute photo-eye fired?──▶ WIN → reset payout counter
       └─▶ no event ──▶ LOSS
→ back to IDLE / AIM (if credits remain)
```

### State details

| State | Player control | Duration / trigger | Notes |
|---|---|---|---|
| AIM | X/Y joystick only. Z locked. | Countdown 10–25 s (typ. 20 s) | Timer expiry auto-drops |
| DESCEND | None (except 2nd-press early-stop on some firmware) | Until lower-limit switch or contact | Claw arms hang open (spring tension) |
| GRIP | None | Dwell 300–600 ms; optional **dig time** (brief press-in for plush) | Closing torque = f(pickup voltage) |
| LIFT | None | Until top limit | **Voltage switches STRONG → LOW here** |
| TRAVEL_HOME | None | Gantry returns (some firmware: left first, then front) | Swing/rail bumps shake prizes loose |
| RELEASE | None | Claw opens above chute; configurable **drop distance** (claw may descend before opening) | |

### Sensors to model as events
- **Top/home limit switch** — ends LIFT, ends TRAVEL_HOME
- **Lower limit switch** — ends DESCEND (or prize-contact detection)
- **Chute photo-eye (IR)** — the ONLY authoritative win signal; resets payout counter
- **Door/tilt/shock sensor** — anti-cheat: shaking machine while arms closed → arms open, return home

---

## 3. The Three-Phase Grip Voltage System

Electrical basis: 120 V AC → transformer → 48 V AC → rectified **48 V DC** bus. Grip strength = coil voltage, set per phase by firmware (VR knobs on old boards, digital menu on new).

| Phase | Name | Applied during | Operator tuning guidance |
|---|---|---|---|
| **STRONG** (Pickup) | VRL1 / "01" | Claw closes at bottom + initial lift | High enough to lift prize **3–5 inches every play**, win or lose — players must see the claw "work" |
| **LOW** (Retention) | VRL2 / "02" | Carry from top position → chute | Set **just below prize weight** so it slips occasionally mid-travel (the near-miss) |
| **BONUS** (Win) | VRL3 / "03" | Full path on designated payout plays | Max voltage; prize carries end-to-end |

### Simulation mapping
```
prong_motor_torque τ = k_torque × V_phase          (N·m per prong)
holding_capacity   ≈ μ_contact × N_normal(τ)        (friction model)
```
Where `V_phase ∈ {V_strong, V_low, V_bonus}` selected by the payout algorithm, switching at the LIFT transition. On non-payout plays the STRONG→LOW drop is what causes emergent mid-air slips for heavier/slicker prizes.

### Additional firmware behaviors
- **Dropping skill** — pre-programmed tease: claw grips convincingly then releases at a scripted point (e.g. reduce voltage near chute). Model as an optional retention-voltage ramp-down zone.
- **Dig time** — brief downward press after bottom contact to bite into plush.
- **Drop distance** — claw descends a set distance above chute before opening (affects bounce-out probability).
- **Auto-weighing (Elaut "automatic claw")** — machine self-calibrates: picks up prize at setup, measures weight, stores it, then auto-derives pickup & retention power so "the product drops due to reduced claw power and not tumbles out." Simulate as: `V_low = weight_to_voltage(m_prize) × (1 − slip_margin)`.

---

## 4. Payout Algorithm & Economics

### 4.1 The manual formula (BMI Gaming manual, via Vox investigation)
> "Input the coin value, the average value of the merchandise, and the profit level. The machine will automatically calculate when to send full strength to the claw."

```
N (plays per win) = prize_cost / (price_per_play × (1 − target_margin))

Example: $0.50/play, $7.00 prize, ~0 margin → N ≈ 14
         padded for profit → machine ships full strength ≈ every 21 plays
```

### 4.2 Anti-pattern jitter
Machines do NOT pay exactly on play N (players would count). Implement:
```
target = N + uniform_int(−J, +J)        // J ≈ 20–30% of N
counter++ each play
if counter ≥ target:  this play is a PAYOUT play (V_bonus full path)
on chute photo-eye:   counter = 0; roll new target
```
Important: counter resets **only on a confirmed win** (photo-eye), so an accidental/skill win also resets the cycle — exactly like real hardware.

### 4.3 Real-world calibration presets

| Preset | Payout setting | Source |
|---|---|---|
| Loose / promo | 1-in-8 to 1-in-10 | operator guides |
| North America average | **1-in-12 to 1-in-18** | AMOA operator survey |
| Typical configured band | 10–30% win rate | multiple manufacturer docs |
| Japan kakuritsu-ki (probability machines) | 20–60 plays | player community + Funsen |
| Settable range on modern boards | Average Games per Win 1–200 | LiFun |
| UK legal note | <70% RTP risks gambling classification | UK Gambling Commission |

### 4.4 Extra modes
- **Play Till Win / Pity timer** — guaranteed win after hard cap; mandatory for high-value prizes.
- **Skill mode (fair)** — full strength every play; typical of Japanese 2-prong UFO catchers. Pure physics, no payout gating.
- **Auto-percentage (P5 on Showtime boards)** — firmware tracks revenue vs prize value and self-adjusts.

---

## 5. Physics Model

### 5.1 Claw assembly
- **Head**: rigid body suspended from cable. 3 prongs (2 in a 2D sim) as rigid bodies on **revolute/hinge joints** at the head.
- **Closing**: motor torque on each hinge, τ = k·V_phase, clamped at joint angle limits.
- **Rigidity (critical for feel)**: real prongs are steel driven through a gearbox — they must never look rubbery. Model each hinge as a **stiff position servo whose drive torque is clamped at τ_max = k·V** (the yield limit = grip strength), **plus a voltage-independent gear-friction damping term** (τ_fric = −clamp(k_f·ω_rel, ±fric_max)). The friction term kills servo ringing and resists backdrive like a real gearbox; the voltage clamp preserves the pry-open slip behavior. Validated 2D values: kp≈30 (×τ_max), k_f≈0.20, fric_max≈0.016, close time ≈0.36 s.
- **Rigidity as an operator parameter**: expose rigidity r ∈ [0.2, 1.0] scaling kp (≈6+24r), k_f (≈0.20r) and fric_max (≈0.016r). This models gearbox condition — 100% is factory-new steel, 20% is a worn rattly claw. Crucially it must NOT touch the voltage clamp: grip strength and mechanical looseness are independent failure modes on real hardware, and headless tests confirm the grab contract (holds at 42 V, slips mid-air at 14 V) is preserved across the full rigidity range.
- **Opening**: spring return (constant opening torque when coil de-energized).
- **Prong tips**: high-friction material (rubber boots μ ≈ 0.8–1.0; bare metal μ ≈ 0.2–0.4). Rubber-tipped + perfectly centered drop can "spring" a prize out — this emerges naturally from symmetric normal forces.

### 5.2 Cable, pendulum & gantry motion
- Model cable as distance joint (stiffness 0.7–0.9) or 2–3 link chain from gantry anchor to claw head.
- Descent/lift = change rest length at U-D motor speed.
- **Gantry motion profile (critical for sway feel)**: never snap the gantry to full velocity — real crane motors ramp. Use a velocity ramp (accel ≈ 4% of top speed per physics tick) toward the commanded speed, and pick a realistic traverse time (~4 s across the cabinet). Watch your units: a speed constant tuned for 60 fps silently doubles at a 120 Hz physics step — this exact bug made our prototype claw "water-ski" 65 px behind the gantry.
- **Cable-guide sway damping**: joint damping in most 2D engines acts only *along* the constraint axis and does nothing for pendulum swing. Add a small lateral drag force on every claw body: `F_x = −c · (v_x,body − v_x,gantry) · m`, with c tuned so the claw settles ~0.3 s after a stop but a deliberate joystick flick still builds swing (validated c ≈ 0.0003 at 120 Hz pixel scale; sway while moving dropped 62 px → 31 px). Apply it to the arms too, not just the head — the arms carry most of the pendulum momentum.
- **This gives you for free:** pre-drop swing technique, momentum landing offset, sway during travel shaking prizes loose ("the return path is the #1 hidden drop killer").

### 5.3 Prize parameter schema
```json
{
  "id": "plush_bear_M",
  "type": "plush | box | ball | capsule",
  "mass_kg": 0.25,
  "com_offset": [0.0, -0.02],
  "friction": 0.85,
  "restitution": 0.1,
  "compliance": 0.6,
  "colliders": ["torso_circle", "head_circle", "arm_L", "arm_R"],
  "snag_points": ["tag", "loop", "ear_L"],
  "notes": "compound collider approximates squish; limbs snag prongs"
}
```
Guidance per type:
| Type | Mass | Friction | Grabability drivers |
|---|---|---|---|
| Plush | 0.1–0.5 kg | 0.7–0.95 | limbs/tags snag; compliant → conforms to prongs |
| Boxed figure | 0.3–1.2 kg | 0.2–0.4 | slick; corner grabs & rail-pivot (hashi-watashi) |
| Ball/capsule | 0.05–0.2 kg | 0.3–0.5 | rolls; symmetric → springs out of centered grabs |

### 5.4 Pile dynamics
Prizes stacked/wedged interact: tightly packed = higher effective extraction force needed; items on top of pile near chute = highest win probability. Seed the pile by dropping prizes with physics at load time (natural settling), never hand-placed transforms.

### 5.5 Engine settings
- Fixed timestep **120 Hz** for physics (stable prong contact), render 60 fps, interpolate.
- Solver iterations high on contacts (prong-grip is a contact-rich problem).
- 3D: **Three.js + Rapier (WASM)**; fallback cannon-es. 2D prototype: **Matter.js**.

---

## 6. Reference Constants

| Parameter | Real-world value |
|---|---|
| DC bus voltage | 48 V |
| Play timer | 10–25 s (typ. 20 s) |
| Grip dwell | 300–600 ms |
| Strong-phase lift proof | prize rises 3–5 in even on losses |
| Cabinet (30–42″ class) | H 73–76″ × W 30–42″ × D 32″ |
| Elaut Big E claw capacity | ~6 kg / 13 lb |
| Motor speeds | per-axis configurable: L-R, F-B, U-D |
| Gantry traverse time | ~4 s full width, velocity-ramped (accel ≈ 4% top speed/tick) |
| Claw sway (tuned) | ≤ ~31 px while moving; settles ~0.3 s after stop |
| Prong close time | ≈ 0.36 s, free-swing wobble ≤ ±0.016 rad at full rigidity |
| Payout counter | 1–200 plays/win settable |
| Home path | some boards: return left first, then front |

---

## 7. Machine Variants (game modes)

1. **US 3-prong crane** — payout-cycled, STRONG/LOW/BONUS voltages. The default "realistic" mode.
2. **Japanese 2-prong UFO catcher** — full strength every play, weak arms; win by nudge/drag/rotate toward chute. Pure skill mode.
3. **Hashi-watashi (bridge)** — boxed prize on two parallel bars; win by shifting the center of mass between rails until gravity drops it. Alternate corner grabs.
4. **Play-Till-Win** — pity-timer mode for high-value prizes.

---

## 8. Realism Test Suite (player techniques the sim MUST support)

If these all work through pure physics + firmware logic, the sim is authentic:

- [ ] **Double-tap early close** — 2nd button press during descent stops and grips at that height (catch a tag/loop)
- [ ] **Pendulum offset drop** — joystick flick pre-drop creates swing; claw lands off-vertical
- [ ] **Slight-offset grab beats dead-center** on rubber-tipped claws (one prong scoops/braces)
- [ ] **Dig time** improves plush grabs
- [ ] **Nudge / push / topple** — win without gripping by knocking prize into chute
- [ ] **One-sided grab rotation** — grabbing one side creates rotational momentum that walks a box
- [ ] **Mid-air slip on STRONG→LOW transition** for prizes heavier than retention capacity
- [ ] **Sway/rail-bump drops** during travel home
- [ ] **Chute-lip bounce-out** if drop distance set high
- [ ] **Counter reset on skill win** — an off-cycle physics win still resets the payout counter

---

## 9. Web App Module Layout

```
/src
  /pcb
    stateMachine.ts     // states, transitions, timers
    payout.ts           // counter, target, jitter, pity, auto-%
    voltage.ts          // phase → voltage → torque mapping
    settings.ts         // operator menu schema + persistence
  /physics
    world.ts            // engine init, fixed-step loop
    cabinet.ts          // walls, floor, chute + photo-eye sensor
    gantry.ts           // kinematic XY carriage, motor speeds
    claw.ts             // head, cable joint, prong hinges, torque
    prizes.ts           // factory from prize schema, pile seeding
  /render
    scene.ts            // Three.js (or canvas 2D) sync layer
  /ui
    controls.ts         // joystick/buttons/keyboard/touch
    operatorMenu.ts     // service-mode panel (the difficulty system)
    hud.ts              // credits, timer, win FX
```

Operator menu = your difficulty system, and it is *authentic*: expose V_strong, V_low, V_bonus, plays-per-win N, jitter J, dig time, drop distance, motor speeds, **prong rigidity (gearbox condition)**, fair-mode toggle — identical to a real service menu.

---

## 10. Build Order Recommendation

1. **2D Matter.js prototype** — validate grip torque model, voltage phases, payout counter (done — see `claw-machine-physics-prototype.html`)
2. Port physics core to **Rapier 3D**, keep the PCB module unchanged (it's engine-agnostic)
3. Prize authoring pipeline (schema above → compound colliders)
4. Operator menu + presets (US arcade / Japan UFO / Fair)
5. Realism test suite (Section 8) as automated + manual checks
6. Polish: sound (motor hum pitch = voltage, relay clicks at phase switches), cabinet art, chute FX
