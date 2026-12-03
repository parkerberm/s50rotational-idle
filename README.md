!!!!**AI-assisted patch, use at your own risk.** I must give some credit/mention to switchleg as this works alongside switchpatch, and they don't need to use AI to write things that are ACTUALLY useful for furthering the tuning on this platform. The code was written with AI assistance (Claude), and most of this readme was too. The patch was checked instruction by instruction, simulated, and reviewed independently before release (by multiple agents, not that calms my mind or should calm yours any...) If you're stupid like me and trust an AI to write code to your car, be my guest ;)**!!!!



## RI PATCH v1.1: Rotational idle for Simos 18.1 (SC8S50) + switchpatch

A fuel-cut **rotational idle** for the MK7 GTI ECU, delivered as a BinToolz .btp code patch with XDF entries for TunerPro. At a standstill with the pedal released, the ECU skips combustion on a rotating cylinder (or pair) every N engine cycles. The cut goes through the factory cylinder shut-off path, so it is a real cylinder cut, not a ghost cam (cam timing is never touched). While it runs, the factory lambda closed-loop control is put on hold, so the fuel trims don't chase the air pumped through the cut cylinders.

## Requirements

| ECU | Simos 18.1, software **SC8S50**

| Base patch | **Switchleg switchpatch 29.33 (S50) is required.** RI PATCH reads switchpatch's active map slot and is designed to sit beside it. BinToolz will **not** stop you from applying it without switchpatch, so check first. |

| Tools | BinToolz (apply the patch), TunerPro (settings), Simos Tools or equivalent (full flash) |

It will **not** work on any other software version. Addresses are specific to SC8S50 and would have to be ported.

## Files

| `RI PATCH v1.1 - S50.btp` | The patch (BinToolz format, 5 blocks) |

| `SC8S50_switchpatch29.33_v1.005_RI_v1.1.xdf` | Switchpatch 29.33 XDF plus the rotational idle settings |

| `RI PATCH v1.1 - listing.txt` | Full disassembly of the added code and the hook sites |

## Remove

BinToolz **Remove** `RI PATCH v1.1 - S50.btp` with **Data = Force**, then full flash. If you ever remove or re-apply switchpatch, remove RI PATCH first.

## Settings (XDF)

Per-slot enable: **Map Switching → Map Slot 1–5 → "Rotational idle enable"** (0 = off, 1 = on).
All other settings are in the **"Rotational Idle"** category:

| XDF address | Setting | Default | Notes |
|---|---|---|---|
| 0x7F700–0x7F704 | Rotational idle enable, slot 1–5 | 0 | Per map slot |
| 0x7F705 | Cut every N engine cycles | 6 | 0 = off; 1 is treated as 2. Smaller = choppier |
| 0x7F706 | Cylinders per cut | 1 | 1 = single rotating cylinder; 2 = alternating pairs (much harder hit) |
| 0x7F708 | Idle speed while active | 1000 rpm | Goes through the factory idle max and ramp; the factory idle wins if it's higher. Capped at 1250 in code. **Keep it below Maximum RPM**, or the idle will hunt. 0 = factory idle |
| 0x7F70A | Maximum vehicle speed | 1.86 mph (3 km/h) | |
| 0x7F70C | Maximum pedal | ~1 % | |
| 0x7F70E | Minimum RPM | 600 | Cranking/stall protection. **The code treats anything below 600 as 600.** This applies only to rotational idle |
| 0x7F710 | Maximum RPM | 1500 | No cuts above this, e.g. while idle ramps down after a blip |
| 0x7F712 | Minimum coolant temperature | 158 °F (70 °C) | |
| 0x7F714 | Start delay | 16 engine cycles | About 8 cycles/s at 1000 rpm, so 16 is about 2 s |

There is no gear condition: it works in P, N, D/S and Tiptronic at a stop. In gear, the raised idle adds a little creep, and the lope is felt more through the car.

### Suggested start point

Chop rate ≈ rpm ÷ 120 ÷ N.

| Sound | N | Cyl/cut | Idle |
|---|---|---|---|
| Choppy, aggressive | 2 | 2 | 975 |


One cylinder per cut sounds like a hiccup more than a lope at most N. Most people will want 2.

## How it works (technical)

### Patch contents (5 blocks)

| Bin offset | Address | Original | New |
|---|---|---|---|
| 0x13E000–0x13E1B5 | 0x8013E000 | zero fill (unused ASW1) | Patch code: `RI_CUT` @0x8013E000, `RI_IDLE` @0x8013E17E, `RI_LAMHOLD` @0x8013E190 (111 instructions) |
| 0x1A5644 | 0x801A5644 | `ld.hu d0,[a15]#0` | `call RI_IDLE` |
| 0x27F700–0x27F717 | 0xA087F700 | zero fill (unused CAL) | Settings |
| 0x2A4114 | 0x808A4114 | `call 0x8089C068` | `call RI_CUT` |
| 0x2C0B04 | 0x808C0B04 | `call 0x808C220C` | `call RI_LAMHOLD` |

None of this overlaps switchpatch (its code is at bin 0x131100–0x132D43, cal 0x27CB10–0x27F494, RAM 0xD000F800–0xD000F8C9) or the other S50 BinToolz patches. The settings block is outside the ECM3-monitored calibration range (0xA080D9AC–0xA0810230), and no factory code references it. Block CRCs are left for the flashing tool to correct, the same as switchpatch. Each routine is entered by `call`, so the upper context (d8–d15, a10–a15) is saved and restored automatically. The routines use only upper-context registers and the intended d0 return value, so no live factory register is disturbed.

### Cylinder cut: `RI_CUT` (hook in the cylinder-cut chain; runs once per crank segment, and periodically while the engine is stopped)
1. Calls factory `0x8089C068`, which builds the per-cycle cylinder-cut request mask at `0xD000E63B` (one bit per cylinder; other factory cut sources go here too).
2. Once per engine cycle (segment index `0xD000E651` = 0), evaluates:
   - the slot enable (slot = switchpatch `0xD000F801`, bounds-checked)
   - N ≠ 0
   - pedal `0xD0012028`, speed `0xD00155B6`, rpm `0xD0012400` (min clamped to ≥ 600), coolant `0xD000C6F5`

   All comparisons are unsigned and inclusive. It then runs the delay counter, the cycle counter, and the rotation (single bit `1 << (rot & 3)`, or pairs `0x9`/`0x6`).
3. On every call, if active, the mask ≠ 0, and the factory isn't already requesting a cut (`E63B == 0`), it writes the mask to `E63B/E623/E624/E69E`. This is the same method switchpatch's rolling anti-lag uses. Factory `0x8089BB44` then merges it into the masks used by injection. If the factory is already cutting for any reason, the patch backs off for that segment.

### Idle target: `RI_IDLE` (inside the factory idle-setpoint max chain)
Replaces one component load in the factory "max of all idle requests" chain with `max(component, RI idle request)`. The factory rate limiter then ramps the final idle setpoint (`0xD0012378`) as usual.

### Lambda hold: `RI_LAMHOLD` (in the factory lambda task `0x808C0AEC`)
A cut cylinder pumps fresh air past the wideband. The sensor correctly reports lean, but closed-loop control wrongly blames the firing cylinders and adds fuel. **V1 was showing high trims, but also could have been my dumbass adding too much E to the tank at last fill up. May remove this and try again without.** The factory lambda task first calls `0x808C220C`, which computes the open-loop (`0xD0001466`) and **hold** (`0xD0001468`) requests from its condition list on every path while the engine runs. It then runs the state machine `0x808C1408`. `RI_LAMHOLD` calls `0x808C220C` unchanged and then, **only if rotational idle is active and the engine-running flag `0xD0000E6D` is set**, raises the factory hold request `0xD0001468 = 1`. In hold (controller state `0xD001990E` = 2):
- **STFT is frozen** (P term zeroed, I term held), **or reset to 0** if the factory itself goes open loop. Factory open-loop requests take priority, and this tune's factory cylinder-cut logic can trigger one. It is never increased to chase the cut cylinders. The state machine may also take a moment to enter hold if the lambda error is large.
- **LTFT adaptation is blocked.**
- The flag is recomputed every lambda-task cycle, so **the hold releases by itself** when rotational idle ends. The factory's normal re-engage delay applies.

Expected in a log while active: AFR/lambda still shows lean spikes (real oxygen in the exhaust), **STFT/LTFT stay flat**, and OBD fuel system status reads 4, "open loop – driving conditions". To confirm the hold, log `0xD0001468` (1 = hold requested) and `0xD001990E` (2 = hold).


