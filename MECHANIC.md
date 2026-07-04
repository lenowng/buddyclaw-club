# BuddyClaw — Game Mechanics

A plain-language description of how the game behaves and what the player experiences. No math or implementation details — see README.md for those.

---

## The Cabinet

The player looks into a glass-fronted arcade claw machine cabinet. Inside are prizes piled on the floor, a gold-rimmed drop opening in the front-left corner, and a claw hanging from a pair of overhead rails. The cabinet has solid invisible walls on all six sides, plus a physical chute shaft and lower collection bin under the floor opening.

---

## The Claw

The claw hangs from a carrier that slides along the overhead rails. It is made of a metal housing and four curved prongs that open and close. A cable connects the housing to a winch on the carrier above.

The cable behaves like real rope: the winch can pay it out or reel it in, it can pull the claw but never push it, and it does not stretch in normal play. The claw is a heavy true pendulum on that rope — when the carrier moves, the claw lags behind and sways, and the character of the swing changes with rope length: docked near the rail it sways quickly, lowered deep into the cabinet it swings in slow, lazy arcs. The swing dies down naturally because the system models pulley/cable drag and guide resistance while dropping, grabbing, and lifting. The housing visibly tilts so it always hangs along the cable.

The carrier uses a motor profile with command smoothing, acceleration limits, and stronger braking than acceleration. It now moves at a brisk arcade pace, but still avoids instant reversals so the claw keeps a believable heavy lag instead of snapping around.

While moving quickly, the claw now damps out shake more aggressively, so it tracks the gantry with a heavy crane-like lag instead of vibrating side to side.

The rail limits are tuned to let the carrier approach the cabinet walls more closely, so wall-adjacent prizes remain playable.

At rail limits, the controller now cancels only the blocked-axis drive, so reaching the X end no longer freezes movement on the other axis.

Rail ends are now soft-limited, so motion eases into the boundary instead of hard-stopping and feels smooth when transitioning to the other axis.

In its resting state the claw is docked near the top of the cabinet.

---

## The Drop Zone

A square-walled opening in the bottom-left corner of the floor. The opening is doubled in size, with a vertical shaft and deeper collection bin underneath. Prizes are only scored after they physically fall through the hole, travel down the shaft, and enter the lower bin volume.

The square wall around the hole is intentionally 2x taller than the low rim used earlier, so drops are guided in and prizes are less likely to hop back out at the rim.

---

## Prizes

Sixteen prizes are placed across the cabinet floor at the start. Their shapes are randomized across square and rectangular block families with different proportions, plus a separate circle prize family, so the cabinet reads more like a stack of arcade boxes than plush toys. There are five variants for each shape family, and each prize gets its own randomized dimensions. The box prizes are plain boxes with no extra appendages, while the circle prizes are pure spheres. Heavier prizes are harder to hold.

When prizes are spawned, the game randomizes their positions across the reachable floor and then spawns them over about 1 second on reset. The game still rejects any position that would start over the drop opening or its rim, and it applies spacing checks so random prizes do not begin in heavy overlap. Each prize also starts just above the floor at its own safe height, with no initial spin or push, and reset spawns stay axis-aligned.

Spawn placement stays inside a reachable play zone, preventing impossible starts where prizes sit in a thin strip the claw can never physically reach.

Prizes added mid-game with P drop from the top of the cabinet and fall under gravity.

---

## Player Flow

### 1. Positioning

The player moves the carrier left, right, forward, and backward with the arrow keys or WASD. Only lateral movement is possible in this phase. The claw swings as the carrier accelerates and brakes.

The player can also drag the camera to orbit around the cabinet and get a better view before committing to a position.

### 2. Dropping

Pressing Space brakes the carrier to a stop and starts the winch with only a short startup delay. The claw descends quickly on the unspooling cable, while guide resistance suppresses lateral drift so it stays mostly vertical.

Landing is detected only when the claw is actually supported from below, so brushing a taller nearby prize from the side will no longer trigger an early grab at the wrong height.

The drop does not go to a fixed depth. The claw stops where it actually lands: on the prize pile, on a tall stack, or near the floor if the spot is empty. After first touch the winch pays out a little extra rope, so the claw goes limp and settles into the pile — nosing between prizes the way a real claw does.

### 3. Grabbing

The prongs close around whatever is beneath the claw. They are mechanically linked by a shared close-drive, so they move in sync like a real four-finger linkage, but each finger can still stall locally on contact. A free prong sweeps shut quickly and fully. A prong pressing against a prize squeezes to the surface with a tight penetration cap, shoving lighter neighbors aside as it curls. If one side is blocked by static structure, the opposite clamping fingers relax slightly to avoid forcing the prize into walls. Prizes get nudged, scooped, or squeezed physically; nothing is scripted. As soon as every prong has either closed fully or seated against something, the claw gives a short squeeze and lifts.

### 4. Rising and Transport

The winch reels the claw back up quickly after a short startup delay. If the claw settled with slack rope there is still a visible tautening jerk, but the motor kick remains mild rather than violent.

The claw rises first, stabilizes, and only then starts horizontal transport toward the drop zone — the player does not steer during this phase.

If the grab catches nothing, the claw does not travel to the drop zone. It reopens at the same drop position and returns control to the player.

**Grip is not guaranteed — this is the heart of the game.** Like a real machine, the claw runs two clamp strengths: full strength while it is down and lifting, then a weaker "carry" strength once it reaches the top and starts traveling to the chute:

- The lift itself almost always succeeds — a caught prize rides up cleanly.
- On most plays the carry strength is **weak**: shortly after the claw tops out, the prongs relax their squeeze and a heavy prize slides down through them somewhere along the traverse — often agonizingly close to the chute. A red "SLIP!" flashes when a carried prize is lost.
- Roughly **every tenth play is a secret bonus play** with near-full carry strength — almost anything it caught makes it home. Winning a prize resets that hidden counter, exactly like a real machine's payout setting.
- Heavier prizes need more grip to hold, so they drop earlier and more often. Light prizes can survive even weak plays.
- Swinging makes everything worse — a claw oscillating on the cable shakes its own grip loose faster.

The GRIP% readout in the HUD shows the remaining grip power while a prize is being carried. The game never reveals whether the current play is a bonus play.

If the claw snags during the rise — a prong hooked on the fence or wedged under the pile — the winch stalls rather than tearing free. After about a second of fruitless pulling the spring-loaded fingers start to yield open and the motor strains progressively harder until the claw comes loose. A snagged play usually costs the prize, not the machine.

### 5. Delivering

Once up, the carrier fine-aligns itself over the drop zone center, then pauses until the claw stops swinging — releasing mid-swing would throw the prize sideways. Grip keeps fading the whole time, so a late slip over the chute is still possible.

### 6. Releasing

The prongs open. The prize falls through the floor opening, down the vertical shaft, and into the lower bin. The fall is fully physical, and the shaft depth prevents bounce-back.

When the prize reaches the lower bin volume, the score increases by one, the prize disappears, and a gold "+1" flashes on screen. The claw then returns control to the player.

---

## Scoring

Each prize that physically reaches the lower collection bin scores one point. Merely touching the top opening is not enough.

Score is shown in the top-right HUD. There is no time limit or maximum score.

---

## HUD

| Display | Meaning |
|---------|---------|
| STATE | Current phase of the claw cycle |
| POS | Carrier position on the rail grid |
| GRIP | Remaining grip power % (only while carrying a prize) |
| SCORE | Total prizes scored this session |
| FPS / Bodies / Prizes | Bottom-left debug info |

The STATE label changes color for each phase so the player can glance at it quickly.

---

## Buttons and Keys

| Input | What it does |
|-------|-------------|
| Arrow / WASD | Move the carrier (with inertia) |
| Space | Drop the claw |
| P | Add a new prize (drops from the top) |
| T | Toggle dark / light theme |
| R | Reset — prizes respawn, claw re-docks, score resets to zero |
| Mouse drag | Orbit the camera around the cabinet |

---

## What Makes It Realistic

- The claw is a heavy, genuine pendulum on an inextensible rope that can only pull — swing speed depends on how much cable is out, the swing settles quickly, and slack rope means the claw just rests where it fell.
- The drop stops where the claw actually touches down, then settles into the pile, instead of descending to a scripted depth.
- The prongs are physical objects: they close fully around small prizes, squeeze to the surface of larger ones without sinking in, shove neighbors aside while sweeping, and stop dead only against the fence.
- The claw runs two clamp strengths like a real machine: strong for the grab and lift, weak for the carry — so prizes drop mid-travel, not mid-lift. Roughly every tenth play is a secret full-power bonus play, and winning resets the counter, mirroring a real operator board's payout setting.
- A slipping prize doesn't vanish or teleport: it slides down through the relaxing prongs under gravity and inherits the claw's motion.
- The winch has limited strength — a snagged claw stalls the motor, the fingers yield under overload, and the motor strains harder until it comes free.
- The claw waits for its swing to settle before releasing, and scoring is depth-gated to the lower bin so top-side bounces do not count.

---

## Edge Cases

- **Empty claw on rise**: if the grab caught nothing, the claw rises and returns to IDLE without traveling through the delivery/release ceremony.
- **Slip before reaching the top**: the prize is lost mid-air and falls back freely. The claw continues its cycle and returns to IDLE.
- **Prize misses the opening**: a released prize that does not enter the floor hole is not scored. It remains in the cabinet and can be grabbed again.
- **Prizes stacked high**: the claw lands on top of a pile and grabs from wherever it settles. Buried prizes are harder to reach.
- **Claw snagged on cabinet structure or pile**: the winch stalls, waits, and the cycle continues; opening the prongs frees the claw.
- **Adding prizes mid-game**: pressing P drops a new prize from the top during any phase without interrupting the current cycle.
- **Reset during a grab**: pressing R immediately clears everything, re-docks the claw at the rail, and starts fresh.
