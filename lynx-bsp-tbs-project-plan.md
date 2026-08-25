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
| Wireframe map | 4-bit page, drawn via 2bpp half-res source (Phase 5) | 1 page + 2 small source buffers | Rotates around a fixed player | **Locked to refresh ÷ 2 or ÷ 3** (measure) |
| Encounter | 4-bit | 2 (see §6) | Animated sprites | ~15fps during combat |

The key structural insight the whole project rests on: **the expensive view is the one that can be static, and the animated view is the one that's nearly free.** That is the inverse of Doom's problem and it is the only reason this is tractable.

### Deliberate scope cuts

- **Flat-shaded floors and ceilings.** Solid colour per sector, blitted as background sprites. Visplanes are pure CPU across most of the screen with no Suzy primitive — they would dominate the frame and they are the least visually important thing at 160×102.
- **Walls drawn by Suzy, not the CPU.** Each screen column (or 2–4 column strip) is a vertically-scaled hardware sprite. The CPU does BSP traversal and projection only; per-pixel work is Suzy's. See Phase 3. Software affine mapping is the fallback, not the plan.
- **Original art and original music.** Doom's textures are 8bpp/256-colour and must be redrawn for 2bpp anyway. Music is the most legally exposed asset (Bobby Prince's compositions are copyrighted separately from the GPL'd engine source) — see §10.
- **No real-time movement.** Stepped, turn-based. Intermediate frames for a move can run at 5fps and read as a camera move rather than lag.

---

## 2. Hardware constraints (the binding ones)

**64KB RAM is the entire address space.** This is the constraint that will kill features, not CPU. Target allocation — every phase reports against this, and Phase 3's RAM gate compares to it:

| Region | Target | Notes |
|---|---|---|
| Zero page, stack, hardware ($FC00–$FDFF), vectors | ~1.3KB | fixed |
| 3D view page (4-bit) | 8160 | cached, redrawn on move |
| Map page (4-bit) | 8160 | reclaimed as encounter back buffer |
| Map source buffers (2× 80×51 @ 2bpp literal) | ~2.6KB | see Phase 5 |
| SCB ring for chunked SPRGO | ~0.5KB | see Phase 3 |
| Level data (resident portion) | ≤16KB | E1M1 whole-map target; else cluster + stream |
| Wall textures | 4–8KB | depends on strip width chosen in Phase 3 |
| Music patterns + player | ~3KB | |
| Code + cc65 runtime | ≤14KB | renderer inner loops in asm |
| Game state, unit roster, save image | ~2KB | save image ≤ EEPROM size |
| **Total** | **~61KB** | ~3KB slack. Expect to fight for it. |

**Reclaim cc65's default collision buffer** ($A058–$C037, 8KB). We never use sprite collision — set SPRSYS nocollide and free the region in the linker config.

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

1. **Math registers: write LSB before MSB.** Writing the low byte of a math operand zeroes its high byte — confirmed pairs are B→A, F→E, H→G, K→J, M→L, P→N (D→C is the exception; the manual says the sign must not change). Writing high-then-low silently destroys your high byte. This is *the* classic Lynx bug. It does **not** apply to Suzy registers generally — and SCBs live in RAM anyway.
2. **ALGO 3 is broken.** SPRCTL1 bit 6 must be zero. The docs are emphatic.
3. **The math unit is shared with the blitter.** A blit destroys pending math results. Cast → divide → use → blit. Cannot batch math and replay it.
4. **Poll MATHWORKING before reading results.** Guard divide-by-zero from day one — BSP projection produces near-zero distances constantly.
   Known math bugs from the spec's *Known Variances*: signed multiply treats $8000 as positive; signed multiply treats 0 as negative (delayed effect — bites the *next* operation); remainder mishandles the top bit in two ways. Keep operands strictly in range and don't trust the remainder.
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

Answers questions that constrain art direction. **The 2-bit display mode is no longer load-bearing** (see Phase 5) — it is a curiosity test, not a gate.

- [ ] **Interpolation test.** Draw 1px lines, alternating-pixel checkerboards, 2px lines. Does the mod's scaler soften single pixels? Informs how thick map lines should read on screen
- [ ] **Refresh rate.** Lynx refresh is programmable — the spec gives timer values for 50Hz and 60Hz (timer 0 = 158 @ 1µs, timer 2 = 104, PBKUP 41 for 60Hz; PBKUP 49 for 50Hz), max is ~78.7Hz, and cc65's TGI offers 50/60/75. Commercial games span the whole range and they all play fine on this unit's LCD mod, so **refresh choice is low-risk on this hardware**. Measure the CPU freed at 50 vs 60 vs 75 (video DMA steals bus cycles) and pick; every "fps" target in this plan is then *refresh ÷ N*
- [ ] **HBlank palette swap test.** Known to flicker or fail on LCD replacement mods (the original panel's slow response hid the artefacts). Test before Phase 8 relies on it
- [ ] Palette sweep — confirm the 12-bit range resolves cleanly on the modern panel
- [ ] *(Optional, 20 min)* 2-bit mode: set DISPCTL bit 2 low, fill a buffer by hand, look. **Mednafen does not emulate this mode** — its display loop always decodes 4-bit nibbles — so it can only be tested on metal. We don't depend on it

**Gate:** refresh rate chosen and recorded; HBlank palette verdict recorded.

---

## Phase 3 — THE SPIKE: one static BSP frame ⚠️

**This phase decides whether the project is viable.** Budget **4–6 weekends** — a from-scratch renderer in cc65 with hardware as the only source of truth is slower than it looks, and an honest estimate keeps the red gate from being rationalised as "one more weekend".

**Goal:** render one frame of one E1M1 sector cluster, from one fixed viewpoint, and time it.

### Approach: Suzy draws the walls

A perspective-projected wall column is exactly a 1-pixel-wide sprite with vertical scaling — which Suzy does in hardware (SPRVSIZ, 8.8 fixed), with screen clipping for free and a per-sprite pen palette (= distance shading, also free). So the CPU does **BSP traversal + projection only** and emits SCBs; Suzy does every pixel.

Cost model from Mednafen's Suzy emulation (`SPR_RDWR_CYC` = 3 ticks @ 16MHz per Suzy RAM access; **emulator model, not measurement — Phase 1 verifies, and the AtariAge "Sprite Speed Tests" / "Suzy Timing" threads have real-hardware numbers to cross-check**):

| Item | Suzy accesses | ≈ time |
|---|---|---|
| SCB fetch (ctl + pos + size, palette reused) | 15 | ~3µs |
| SCB fetch with palette reload | 23 | ~4.5µs |
| Source line init + packed data read | ~4 per source line | ~0.75µs |
| Pixel write (read-modify-write nibble) | 2 | ~0.375µs |
| **One 64-texel column drawn 100px tall** | | **~90µs** |
| **160 columns, ceiling+wall+floor strips each** | | **~10–15ms before overdraw** |

Even if the model is 3× optimistic that is ~40ms against a 500ms budget. The equivalent software path (16K pixels × ~40 CPU cycles at ~3.2M cycles/s) is ~200ms *before* texture sampling. This is the primary approach; software affine mapping is the fallback.

Design consequences, all to be tested here:

- [ ] **Texture storage is column-major strips.** A source line = one destination row, so a wall column needs the texel column as consecutive sprite lines. Literal sprites cost 1 offset byte + ≥1 data byte per line, so a 1-wide 64-tall strip is 128 bytes and a 32×64 texture becomes **4KB (8× the packed size)**. Mitigate with wider strips: 4-wide strips pack 4 texels (8 bits) into the data byte → **1KB per 32×64 texture**, at the cost of the perspective step being constant across each 4px strip (fine at 160px wide; this *is* the affine subdivision). Decide strip width by eye in this phase. 32×32 textures halve it again
- [ ] **Floor and ceiling per strip, not per visplane.** Two extra sprites per strip: a 1×1 solid-colour sprite scaled to (strip width × rows above wall) and another for rows below. Handles differing sector floor heights/colours trivially, no span logic. ~3 sprites per strip. Alternative if the overhead bites: Suzy trapezoids (1×1 sprite + STRETCH) — one rectangle + one right triangle per seg
- [ ] **Painter's order first.** BSP gives back-to-front for free; Suzy eats the overdraw. Only add front-to-back column clip ranges if the profiler says overdraw is the problem
- [ ] **SCB ring + chunked SPRGO.** 480 SCBs × 15 bytes is 7KB — don't build the whole frame's SCB list. Ring of ~16–32 SCBs, fire SPRGO per chunk, refill while waiting. This *is* the "chunk the renderer so interrupts breathe" requirement from §2; it falls out for free
- [ ] **Collision off** (SPRCOLL bit 5 / SPRSYS nocollide). Otherwise every sprite writes the collision buffer we've reclaimed
- [ ] **Math unit ordering:** projection divides must complete and be read *before* each SPRGO — the blitter clobbers pending math (landmine #3). Compute a chunk's worth of columns, then blit
- [ ] Far walls: VSIZ < 1.0 still walks every source line, so a distant 64-texel column costs ~64 line reads to draw ~10 rows. If this dominates, add a half-height mip per texture (another 25% RAM) — measure first

### Steps

- [ ] **Minimal exporter first, never hand-craft.** A ~50-line `omgifol` script that dumps one E1M1 cluster to a binary blob with 16-bit fixed-point coords, no REJECT, no BLOCKMAP, using Doom's own nodes for now. This is stage 0 of the Phase 4 pipeline, not throwaway. **Nothing from the WAD is ever typed by hand**
- [ ] BSP traversal — point-vs-partition sign tests. Cheap; it's a sorting structure and 6502s can sort
- [ ] Wall segment projection → per-strip (x, top, bottom, texture column, palette)
- [ ] SCB emission + chunked SPRGO
- [ ] Per-strip floor/ceiling fills
- [ ] **Time every stage separately** with the Phase 1 harness. Report CPU time and Suzy time as separate numbers — they have separate fixes

**Gates:**

| Frame time | Verdict |
|---|---|
| <500ms | Green. Proceed as planned |
| 500ms–1.5s | Amber. Viable but tight. Cut aggressively: wider strips, smaller viewport, front-to-back clipping to kill overdraw |
| >1.5s | Red. Stop and reconsider. Either shrink the viewport hard (128×64 with a static HUD frame) or revisit whether E1M1-correctness can survive a simplified geometry format |

Also record: **peak RAM used by one cluster** and **texture RAM at the chosen strip width**, against the §2 budget table.

---

## Phase 4 — Conversion pipeline

Only worth building once Phase 3 says the renderer works. Build it as **staged files on disk**, not a monolith — when map 7 renders wrong you need to inspect stage output, not add print statements.

```
WAD ──> extract ──> geometry.json ──> nodebuild ──> level.bin
                         │                              │
                    debug PNG                      size report
```

- [ ] `omgifol` extraction → JSON (grows out of the Phase 3 minimal exporter; hand-*editable* for fixing a broken map, never hand-*authored*)
- [ ] Own node builder in Python. **Do not ship Doom's nodes** (Phase 3 borrows them to get moving; this replaces that)
- [ ] Emit the **movement graph / LOS data** once §8 decides what that is — the pipeline is where it lives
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

**No 2-bit display mode required.** Suzy's destination is always packed 4-bit nibbles (Mednafen's `WritePixel` is a nibble read-modify-write and nothing else exists), so it could never have blitted into a 2-bit page — but we don't need it to:

- [ ] Draw lines into an **80×51 buffer that *is* the source data of a 2bpp literal sprite** (~1.3KB including per-line offset bytes). Every line is 1px in the small buffer and half as long → ~4× cheaper than drawing at full res
- [ ] Blit it **2× scaled into a normal 4-bit page** (SPRHSIZ = SPRVSIZ = $0200). 1px source lines become 2px on screen — which also answers the interpolation worry from Phase 2
- [ ] Build the literal sprite header structure once at startup; overwrite only pixel bytes per frame
- [ ] **Double-buffer at the small-buffer level** (2 × ~1.3KB). The ~8KB blit is the "flip"; a few ms, done in vblank, no tearing
- [ ] Vertex list + edge indices so each vertex transforms once, not twice
- [ ] Bounding-box cull against the viewport before transforming
- [ ] sin/cos tables; Suzy multiply for the products
- [ ] Cohen–Sutherland clipping per segment
- [ ] Clear the small buffer with a CPU fill (1.3KB — trivial); clearing is no longer a Suzy job

**Target:** full rotation at refresh ÷ 2 (e.g. 30fps at 60Hz, 37.5 at 75Hz). Measure it.

---

## Phase 6 — Page layout and screen switching

**Baseline:**
```
3D view          8160  (4-bit, cached)
map page         8160  (4-bit; the 2× blit target)
map source A    ~1300  (2bpp literal sprite data)
map source B    ~1300
                -----
               ~18900   vs 16320 for plain double buffering — and one fewer display mode to own
```

- [ ] All buffer addresses **4-byte aligned** (DISPADR ignores low 2 bits)
- [ ] Switch DISPADR in vblank off a timer 2 interrupt. DISPCTL no longer changes between screens (everything is 4-bit), which removes the top-half/bottom-half depth-split failure mode entirely
- [ ] Palette reload on each switch (32 bytes)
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
- [ ] **Pen palettes do all shading.** Same texture data, darker palette for distant columns — with Suzy-drawn columns this is literally one SCB field per strip. Distance shading, wall variants, lit/unlit states — all from one copy of the data. On a 64KB machine this is the difference between three textures and twelve
- [ ] SPRCTL1 b3 (reuse palette) to skip reloads where possible
- [ ] Textures are stored as column-major sprite strips (Phase 3), so a 32×64 texture is ~1KB at 4-wide strips, not 512 bytes. 8 wall types ≈ 8KB; 32×32 halves it. Choose against the §2 budget table
- [ ] **Hand-drawn, not quantised.** Automated reduction of a 64×64 Doom texture to four colours produces mud
- [ ] Use the debug PNG output to harvest E1M1's *floorplan rhythm* — choke points, ambush rooms, loops — as reference
- [ ] Consider HBlank palette swaps (timer 0) for a sky/floor gradient. A few entries per line, not all sixteen. **Only if the Phase 2 test passed on the LCD mod** — this trick is known to misbehave on replacement panels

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
- [ ] Fixed logic tic decoupled from render (steal Doom's architecture, not its 35Hz). Tic rate = the Phase 2 refresh ÷ 2 or ÷ 3 — never a number assumed in advance
- [ ] **Save format designed against the ~1KB EEPROM ceiling**, not retrofitted. Confirm which EEPROM type the build declares
- [ ] Cart streaming at turn boundaries
- [ ] Movement animation: 3–4 intermediate 3D frames at ~5fps, reads as a camera move

---

## 4. Risk register

| Risk | Phase | Mitigation |
|---|---|---|
| BSP frame >1.5s | 3 | Shrink viewport to 128×64 with static HUD; coarser subdivision; fewer columns |
| Suzy per-column cost model wrong by >3× | 1/3 | Wider strips; software affine fallback; cross-check against AtariAge measured numbers before Phase 3 |
| Column-major textures blow RAM | 3 | 4-wide strips, 32×32 textures, fewer wall types |
| RAM exhausted by level data | 3/4 | More aggressive offline merging; smaller clusters; stream per-room |
| Display interpolation softens 1px | 2 | Scaled 2× map buffer (already the plan) |
| HBlank palette tricks fail on LCD mod | 2/8 | Test in Phase 2; sky gradient is optional |
| Game-design decisions (§8) made late and invalidate pipeline output | 4 | Decide movement model before Phase 4 emits final formats |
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

§1 makes E1M1's geometry non-negotiable, so **the level data is a derivative of copyrighted WAD content** — the engine source is GPL, the WADs are not, and the shareware WAD's licence forbids derivative works. Textures and art are redrawn from scratch (already forced by the pixel budget), which is fine. The **music** is the other exposed asset: Bobby Prince's compositions are copyrighted separately, and he has been notably active about it.

Resolution, and it fits the Phase 4 architecture exactly: **ship the engine and the converter, never the level data.** The player supplies their own `DOOM1.WAD`; `make maps` produces `level.bin`. Freedoom provides a redistributable WAD for CI and demos even though its maps differ. Same rule for music: convert on the user's machine, or ship an original score.

Fine for a personal build on your own cart regardless. Resolve before any public release.

---

## 8. Open game-design decisions (acknowledged, deliberately deferred)

We are learning the hardware while we plan, and there is a lot to learn — so these are **not decided here**, but they must be decided before the pipeline's output formats freeze (Phase 4), because each one changes what the converter emits.

- **Movement model.** Doom geometry is continuous; tactics needs discrete positions. Waypoint graph? Grid overlay? Sector-as-tile? Decides what "a move" is, how many 3D re-renders it costs, and what Phase 4 emits
- **Units in the first-person view.** Currently units exist only on the encounter screen. If the player can't see what they're about to walk into, the 3D view is scenery. Billboard sprites clipped against a 160-byte per-strip depth array is cheap and fits the Suzy-column renderer — but it isn't in the plan yet
- **Line of sight / range.** BSP trace is fine (we dropped REJECT), but LOS rules are a game-design question first
- **Encounter screen design.** Warhammer-lineage; probably borrowing from something else too. Not landed. Phase 7 describes a *rendering* strategy, not a *design* — revisit both together
- **Turn structure, action economy, roster size** — Phase 10 lists them; none are designed

---

## 7. The one-line summary

Build the measurement harness, then spike a single static BSP frame of E1M1 with Suzy drawing the wall columns, and time it. Everything else in this plan is contingent on that number.
