# Atari Lynx BSP Tactics — Project Plan

**Target hardware:** Atari Lynx Mk2, modern LCD mod, RetroHQ GameDrive flashcart
**Toolchain:** cc65 (`lynx` target) + 6502 asm, Mednafen for iteration, real hardware for truth
**Status:** planning — nothing built yet

---

## 1. What we are building

A **turn-based tactics game** (Warhammer-lineage) rendered with a **BSP engine** on Doom map geometry.

The gameplay is not Doom. The *geometry* is. E1M1 must be recognisable and correct when you stand in it — that is the non-negotiable requirement that forced the BSP decision over a raycaster.

Three screens:

| Screen | Depth | Buffers | Motion | Budget |
|---|---|---|---|---|
| First-person 3D | 4-bit | 1 (cached) | Static, redraw on move | **Latency**, not framerate. Target <500ms, accept up to ~1.5s |
| Wireframe map | 2-bit | 2 (double) | Rotates around a fixed player | **30fps locked** |
| Encounter | 4-bit | 2 (see §6) | Animated sprites | ~15fps during combat |

The key structural insight the whole project rests on: **the expensive view is the one that can be static, and the animated view is the one that's nearly free.** That is the inverse of Doom's problem and it is the only reason this is tractable.

### Deliberate scope cuts

- **Flat-shaded floors and ceilings.** Solid colour per sector, blitted as background sprites. Visplanes are pure CPU across most of the screen with no Suzy primitive — they would dominate the frame and they are the least visually important thing at 160×102.
- **Affine texture mapping**, subdivided per segment. Perspective error is invisible on short segments and E1M1's segments are mostly short. Converts a per-column divide into a per-subdivision divide.
- **Original art and original music.** Doom's textures are 8bpp/256-colour and must be redrawn for 2bpp anyway. Music is the most legally exposed asset (Bobby Prince's compositions are copyrighted separately from the GPL'd engine source) — see §10.
- **No real-time movement.** Stepped, turn-based. Intermediate frames for a move can run at 5fps and read as a camera move rather than lag.

---

## 2. Hardware constraints (the binding ones)

**64KB RAM is the entire address space.** After two 4-bit screen buffers you have ~46KB for code, level data, textures, and game state. This is the constraint that will kill features, not CPU.

**Cart ROM is not memory-mapped.** 512KB streams in through a block interface. Turn boundaries are natural paging points — another thing TBS gives us for free.

**Suzy halts the CPU while blitting.** No parallelism. A long uninterrupted blit sequence delays interrupt servicing, which causes audible music jitter and input lag. **Chunk the renderer** — render N columns, let interrupts breathe, continue.

**EEPROM saves cap around 1KB** even on the largest type. Campaign state must be designed to fit from day one, not retrofitted.

### Register facts worth having on one page

```
DISPCTL   $FD92   b3 colour, b2 4-bit(1)/2-bit(0), b1 flip, b0 video DMA enable
DISPADR   $FD94/95   display start; low 2 bits must be 00 (4-byte aligned)
GREEN     $FDA0-AF   low nibble = green
BLUERED   $FDB0-BF   high nibble = blue, low nibble = red
SPRCTL0   $FC80   b7-6 bits-per-pixel-1; b2-0 sprite type
SPRCTL1   $FC81   b7 literal; b6 ALGO 3 — MUST BE 0, BROKEN; b3 reuse palette
SPRSYS    $FC92   write: b7 signmath, b6 accumulate
                  read:  b7 MATHWORKING, b6 MATHWARNING, b2 UNSAFE_ACCESS
SPRINIT   $FC83   write $F3 >100ms after power-up, before any sprite
MATH      $FC52-57, $FC60-63, $FC6C-6F
Timer 0   $FD00   horizontal line timer — HBlank palette interrupts
Timer 2   $FD08   vertical counter — frame sync
MSTEREO   $FD50   1 disables that channel→ear connection
```

### Suzy landmines

1. **Write LSB before MSB.** Any CPU write to an LSB in the SCB range zeroes the corresponding MSB. Writing high-then-low silently destroys your high byte. This is *the* classic Lynx bug.
2. **ALGO 3 is broken.** SPRCTL1 bit 6 must be zero. The docs are emphatic.
3. **The math unit is shared with the blitter.** A blit destroys pending math results. Cast → divide → use → blit. Cannot batch math and replay it.
4. **Poll MATHWORKING before reading results.** Guard divide-by-zero from day one — raycasting and BSP both produce near-zero distances constantly.
5. **SPRSYS read bits ≠ write bits.** Read-modify-write on it is meaningless. Keep a RAM shadow.

---

## 3. Phase ordering principle

Front-load the unknowns. Every phase below either **closes a loop** or **answers a question that could kill the project**. Gates are explicit; do not proceed past a red gate by rationalising.

The single most important number in this entire plan is **how long one BSP frame takes**. Phase 3 exists solely to find it out, and everything downstream is contingent on the answer.

---

## Phase 0 — Close the loop (1 evening)

**Goal:** prove code written on the desktop runs on the actual Lynx.

- [ ] Install cc65, confirm `lynx` target builds
- [ ] Mednafen + `lynxboot.img` running
- [ ] Clone the cc65 blank project template, build unmodified
- [ ] `.lnx` header set to **1024-byte blocks / 256KB** — the homebrew standard. Wrong block size is the classic "boots in emulator, black screen on hardware" failure
- [ ] Copy to GameDrive SD, boot on the Mk2
- [ ] Obtain the **mains adapter** (9V 1A barrel) — six AAs last ~4 hours and you will not tolerate that during dev

**Gate:** unmodified template running on hardware. Do not write a line of real code before this.

---

## Phase 1 — Measurement harness (1 evening)

You cannot optimise what you cannot measure, and every cycle estimate in this conversation is extrapolation, not measurement. Some are probably wrong by 2×.

- [ ] Timer-based profiler: spare Mikey timer on a 1µs source, read before/after a section, report tick counts
- [ ] Raster bar: write a different value to palette entry 0 at section boundaries; the split position on screen shows visually where time goes. Ten minutes to implement, immediately readable
- [ ] On-screen frame time readout

**Gate:** you can print "this took N µs" for any block of code, on hardware.

---

## Phase 2 — Display characterisation (1 evening)

Answers questions that constrain art direction and the whole 2-bit plan.

- [ ] **Interpolation test.** Draw 1px lines, alternating-pixel checkerboards, 2px lines. Does the mod's scaler soften single pixels? Determines whether the map is 1px or needs the scaled-buffer approach
- [ ] **2-bit mode test.** Set DISPCTL bit 2 low, fill a buffer by hand, confirm 4 pens display correctly
- [ ] **Can Suzy blit into a 2-bit buffer?** Unknown. The blitter writes 4-bit pixels; the packing does not obviously match. Test a literal sprite blit into a 2-bit page and look at what comes out
- [ ] **Refresh rate.** Try reprogramming timers 0/2 + PBKUP for lower refresh. Video DMA steals bus cycles, so lower refresh = more CPU. Does the mod's scaler lock at 40Hz? At 50?
- [ ] Palette sweep — confirm the 12-bit range resolves cleanly on the modern panel

**Gates:**
- 2-bit mode works → map plan stands
- 2-bit mode broken or Suzy can't blit into it → map falls back to 4-bit + software lines, costs ~8KB RAM and ~4× map draw time. **Record which branch you're on; several later phases depend on it**

> 2-bit mode is essentially untrodden ground. No commercial game used it, so emulator behaviour may not match hardware and hardware may not match the docs. Prove it on metal.

---

## Phase 3 — THE SPIKE: one static BSP frame ⚠️

**This phase decides whether the project is viable.** Two or three weekends. Do not skip, do not shortcut, do not build anything else first.

**Goal:** render one frame of one E1M1 sector cluster, from one fixed viewpoint, and time it.

- [ ] Hand-craft (or crudely script) a minimal binary level: one cluster of E1M1, 16-bit fixed-point coords, no REJECT, no BLOCKMAP
- [ ] BSP traversal — point-vs-partition sign tests. This part is cheap; it's a sorting structure and 6502s can sort
- [ ] Wall segment projection
- [ ] Affine texture mapping, subdivided per segment
- [ ] Flat-shaded floor/ceiling fills as background sprites
- [ ] Column occlusion clipping
- [ ] **Time every stage separately** with the Phase 1 harness

**Gates:**

| Frame time | Verdict |
|---|---|
| <500ms | Green. Proceed as planned |
| 500ms–1.5s | Amber. Viable but tight. Cut aggressively: fewer columns, smaller viewport, coarser subdivision |
| >1.5s | Red. Stop and reconsider. Either shrink the viewport hard (128×64 with a static HUD frame) or revisit whether E1M1-correctness can survive a simplified geometry format |

Also record: **peak RAM used by one cluster**. If a single cluster doesn't leave room for code, the level format needs another pass.

---

## Phase 4 — Conversion pipeline

Only worth building once Phase 3 says the renderer works. Build it as **staged files on disk**, not a monolith — when map 7 renders wrong you need to inspect stage output, not add print statements.

```
WAD ──> extract ──> geometry.json ──> nodebuild ──> level.bin
                         │                              │
                    debug PNG                      size report
```

- [ ] `omgifol` extraction → JSON (hand-editable, so a broken map can be fixed without touching the WAD)
- [ ] Own node builder in Python. **Do not ship Doom's nodes**
- [ ] Merge collinear segs; drop REJECT and BLOCKMAP entirely
- [ ] Quantise to 16-bit fixed point; verify nothing degenerates
- [ ] Precompute per-seg constants the renderer would derive at runtime — normals, lengths, texture stepping bases. Every cycle moved into Python is a cycle the Lynx doesn't spend
- [ ] **Debug PNG renderer** — top-down map view
- [ ] **Desktop software rasteriser** — renders `level.bin` from a given viewpoint. Essential: when E1M1 looks wrong on hardware you must be able to tell whether the bug is in the converter or the 6502 code
- [ ] **Size report on every build.** Nodes, segs, sectors, textures, total, per map. You will blow the RAM budget repeatedly and you need to know which map and which lump did it
- [ ] **Determinism.** Sort everything, no dict-order iteration, seed any randomness. Otherwise byte-diffing two builds tells you nothing

**Target:** E1M1 at 15–25KB (down from ~60KB of raw lumps).

**Gate:** `make maps` converts E1M1 end-to-end, and the desktop rasteriser output matches the Lynx output.

---

## Phase 5 — Wireframe map

The screen that actually needs framerate, and the cheap one.

**If Phase 2 went green on 2-bit:**
- [ ] Render into an **80×51 offscreen buffer**, blit 2× via Suzy with a **literal sprite** (SPRCTL1 b7). Every line is 1px in the small buffer and half as long → ~4× cheaper than drawing at full res
- [ ] Build the literal header structure once at startup; overwrite only pixel bytes per frame
- [ ] Two 2-bit pages at 4080 each

**If Phase 2 went red:**
- [ ] Software Bresenham at full res, 4-bit. ~30 cycles/pixel with nibble RMW
- [ ] 2px lines snapped to even X are *cheaper* than 1px for steep lines (whole-byte write, no read/mask) but cost ~1.3–1.6× overall once shallow lines are thickened vertically

Either way:
- [ ] Vertex list + edge indices so each vertex transforms once, not twice
- [ ] Bounding-box cull against the viewport before transforming
- [ ] sin/cos tables; Suzy multiply for the products
- [ ] Cohen–Sutherland clipping per segment
- [ ] Clear via background-sprite fill, never a CPU loop

**Target:** 30fps with full rotation. Measure it.

---

## Phase 6 — Page layout and screen switching

**Baseline (green path):**
```
3D view       8160  (4-bit, cached)
map A         4080  (2-bit)
map B         4080  (2-bit)
             ------
             16320   = same cost as plain double buffering
```

- [ ] All buffer addresses **4-byte aligned** (DISPADR ignores low 2 bits)
- [ ] Switch DISPCTL **and** DISPADR together, in vblank, off a timer 2 interrupt — otherwise you get a horizontal split with the top decoded at one depth and the bottom at another
- [ ] Palette reload on each switch (32 bytes for 4-bit, a handful for 2-bit)
- [ ] Invalidate the 3D cache only when a unit actually moves

**Encounter screen buffers:** during combat the 3D view isn't displayed, so **reclaim its 4-bit page** and run the encounter at 16 colours there, double-buffered against one map page. Re-render the 3D view on combat exit — one slow frame nobody notices. Sixteen colours on the thing you stare at during the most dramatic moment is worth it.

---

## Phase 7 — Encounter screen

**Not a real render.** It's a plausible backdrop plus a large sprite.

- [ ] Backdrop from sector properties — wall texture, floor colour, light level — as a couple of large scaled sprites. Suzy's stretch does the perspective free
- [ ] Enemy blitted at whatever size reads well, independent of actual distance
- [ ] Cost: a handful of blits, a few ms. Re-running BSP from a synthetic camera would be hundreds of ms *and look worse*, because a real render of an enemy across the room is a small ambiguous blob
- [ ] **Transition:** palette fade (walk 16 entries toward black over 4–5 frames, swap DISPADR, walk back) or a blitter zoom — enemy sprite scaling up across a few frames. Either sells the cut as cinematic
- [ ] Animation via hardware scaling: an attack lunge is one sprite with a changing size value, not a drawn sequence
- [ ] Budget **8–12 frames of art per unit type**; let scale, flip, position offset and a palette flash on impact do the rest

**Target:** ~15fps. Sprite blitting is the one thing this hardware is unambiguously fast at.

---

## Phase 8 — Art pipeline

- [ ] **2bpp wall textures.** Quarter the memory of 4bpp; the per-sprite pen palette decides which four of your sixteen screen pens they land on
- [ ] **Pen palettes do all shading.** Same texture data, darker palette for distant columns. Distance shading, wall variants, lit/unlit states — all from one copy of the data. On a 64KB machine this is the difference between three textures and twelve
- [ ] SPRCTL1 b3 (reuse palette) to skip reloads where possible
- [ ] 32×64 tiles at 512 bytes each — 8 wall types ≈ 4KB
- [ ] **Hand-drawn, not quantised.** Automated reduction of a 64×64 Doom texture to four colours produces mud
- [ ] Use the debug PNG output to harvest E1M1's *floorplan rhythm* — choke points, ambush rooms, loops — as reference
- [ ] Consider HBlank palette swaps (timer 0) for a sky/floor gradient. A few entries per line, not all sixteen

---

## Phase 9 — Audio

CPU cost is a non-issue: a tracker player is ~1000–1500 cycles per tick, under 2% at 50Hz. What it actually costs is **RAM** (a few KB of patterns) and **interrupt latency**.

- [ ] Four channels: bass pedal (integrate mode, sustained) / lead (short LFSR taps, pulse-ish) / harmony (detuned or octave up) / percussion (long-sequence noise taps — the Lynx does this genuinely well)
- [ ] **Per-channel volume envelopes in the player.** This is where the effort goes. E1M1's identity is the palm-muted sixteenth chug: reset the shift register per note, ramp volume down per tick. Right envelope = unmistakable even with crude tones. Wrong = a drone that happens to share notes
- [ ] MUS lumps → MIDI (solved conversion) → community MIDI-to-Lynx tools for a first pass, then hand-edit to four voices. A straight conversion will have too many parts and will drop the wrong ones
- [ ] **Chunk the renderer** so interrupts breathe. A 200ms uninterrupted blit sequence will make music lurch audibly. Fixes input responsiveness too
- [ ] MSTEREO routing per channel

---

## Phase 10 — Game systems

Only after rendering is proven.

- [ ] Turn structure, unit roster, action economy
- [ ] Fixed logic tic decoupled from render (steal Doom's architecture, not its 35Hz — 35 doesn't divide 60 and reprogramming to 70Hz costs CPU via increased video DMA. Take 30)
- [ ] **Save format designed against the ~1KB EEPROM ceiling**, not retrofitted. Confirm which EEPROM type the build declares
- [ ] Cart streaming at turn boundaries
- [ ] Movement animation: 3–4 intermediate 3D frames at ~5fps, reads as a camera move

---

## 4. Risk register

| Risk | Phase | Mitigation |
|---|---|---|
| BSP frame >1.5s | 3 | Shrink viewport to 128×64 with static HUD; coarser subdivision; fewer columns |
| 2-bit mode unusable | 2 | 4-bit map, software lines, −8KB RAM |
| Suzy can't blit to 2-bit | 2 | Same fallback; lose the 4× scaled-buffer saving |
| RAM exhausted by level data | 3/4 | More aggressive offline merging; smaller clusters; stream per-room |
| Display interpolation softens 1px | 2 | Scaled 2× buffer (already the preferred plan) |
| Music jitter from long blits | 9 | Chunked rendering (do this regardless) |
| Cycle estimates wrong by 2× | all | Phase 1 harness before anything else |

---

## 5. References

- **42Bastian's hardware appendix** — the register-level doc everyone actually uses
- **cc65 Lynx docs** — memory map, TGI driver, buffer addresses
- **atarilynxdev.net** — community wiki
- **AtariAge Lynx Programming forum** — where working music drivers and tooling get shared
- **Chocolate Doom source** — cleanest renderer reference
- **omgifol** — Python WAD library

---

## 6. Legal note

Original art and original level geometry are already required by the pixel and RAM budgets, which sidesteps most exposure. The **music is the most exposed asset** — Bobby Prince's compositions are copyrighted separately from the GPL'd engine source, and he has been notably active about it. Fine for a personal build on your own cart. Worth resolving before any public release.

---

## 7. The one-line summary

Build the measurement harness, then spike a single static BSP frame of E1M1 and time it. Everything else in this plan is contingent on that number.
