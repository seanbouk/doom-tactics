# Atari Lynx BSP Tactics — Project Plan

**Target hardware:** Atari Lynx Mk2, BennVenn IPS LCD mod, RetroHQ GameDrive flashcart
**Orientation:** **portrait** — console held vertically, screen is 102 wide × 160 tall (Klax / Gauntlet III / Raiden precedent). Decided after the Luchsenstein thread; see Phase 3
**Toolchain:** cc65 (`lynx` target) + 6502 asm (llvm-mos to be evaluated in Phase 0), Felix/GearLynx for iteration, real hardware for truth
**Status:** planning — nothing built yet

---

## 1. What we are building

A **turn-based tactics game** (Warhammer-lineage) rendered with a **BSP engine** on Doom map geometry.

The gameplay is not Doom. The *geometry* is. E1M1 must be recognisable and correct when you stand in it — that is the non-negotiable requirement that forced the BSP decision over a raycaster.

Three screens (portrait — 102 wide × 160 tall):

| Screen | Depth | Buffers | Motion | Budget |
|---|---|---|---|---|
| First-person 3D | 4-bit | 1 (cached) | Static, redraw on move | **Latency**, not framerate. Target <500ms, accept up to ~1.5s |
| Wireframe map | 4-bit, drawn via 2bpp half-res source (Phase 5) | region or page + 2 small source buffers | Scrolls and rotates around a fixed player marker — **this is the movement control** | **30fps** (refresh ÷ 2 at 60Hz) |
| Encounter | 4-bit | 2 (see Phase 6) | Animated sprites | ~15fps during combat |

Whether the 3D view and the map share one portrait screen (102×100 view over a 102×60 map strip) or remain separate switched screens is **an open question the Phase 3 spike answers** — see Phase 6.

The key structural insight the whole project rests on: **the expensive view is the one that can be static, and the animated view is the one that's nearly free.** That is the inverse of Doom's problem and it is the only reason this is tractable.

### Deliberate scope cuts

- **Flat-shaded floors and ceilings.** Solid colour per sector, blitted as background sprites. Doom-style visplanes are pure CPU; as STRETCH/TILT trapezoids per seg (Phase 3) they cost one Suzy sprite each and are the least visually important thing at 102×160 anyway.
- **Walls drawn by Suzy, not the CPU — one sprite per wall segment.** In portrait, a screen column is a Suzy row, so a perspective wall is a single sprite with STRETCH (height change per column) and TILT (top-edge slope). The CPU does BSP traversal and two endpoint projections per seg; per-pixel work is Suzy's. See Phase 3. Landscape per-column strips are fallback one; software affine mapping is fallback two.
- **Original art and original music.** Doom's textures are 8bpp/256-colour and must be redrawn for 2bpp anyway. Music is the most legally exposed asset (Bobby Prince's compositions are copyrighted separately from the GPL'd engine source) — see §10.
- **No real-time movement.** Stepped, turn-based. Intermediate frames for a move can run at 5fps and read as a camera move rather than lag.

---

## 2. Hardware constraints (the binding ones)

**64KB RAM is the entire address space.** This is the constraint that will kill features, not CPU. Target allocation — every phase reports against this, and Phase 3's RAM gate compares to it:

| Region | Target | Notes |
|---|---|---|
| Zero page, stack, hardware ($FC00–$FDFF), vectors | ~1.3KB | fixed |
| 3D view page (4-bit) | 8160 | cached, redrawn on move |
| Map page (4-bit) | 0 or 8160 | **0 if the spike picks the shared-screen layout**; else a page, reclaimed as encounter back buffer |
| Map source buffers (2× half-res 2bpp literal) | ~1–2.6KB | 51×30 for a map strip, 51×80 for a full map screen — see Phase 5 |
| SCB ring for chunked SPRGO | ~0.5KB | see Phase 3 |
| Level data (resident portion) | ≤16KB | E1M1 whole-map target; else cluster + stream |
| Wall textures | ~4.5KB | 8 × 32×64 @ 2bpp as ordinary packed sprites (~550 bytes each) — portrait makes the whole texture one sprite |
| Music patterns + player | ~3KB | |
| Code + cc65 runtime | ≤14KB | renderer inner loops in asm |
| Game state, unit roster, save image | ~2KB | save image ≤ EEPROM size |
| **Total** | **~50–58KB** | 6–14KB slack depending on the layout decision. Better than it was; still expect to fight for it. |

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
- [ ] **Evaluate llvm-mos as an alternative.** It targets the Lynx, jum's 2026 Suzy speed tests were built with it, and it generates far better code than cc65. Precedent for cc65 being *enough*: Luchsenstein 3D (obschan, 2013) is a raycaster in cc65 C with ~20% inline asm and players put it at 20–30fps. Pick one in Phase 0 and don't revisit
- [ ] Emulator: **Felix or GearLynx**, not Handy/Mednafen. 42Bastian (July 2026): "most accurate emulator as of today is GearLynx, next Felix. Least Handy (and derivatives)". Handy-family Suzy timing is ~2× slow at scale 1 and wrong in the other direction when scaling; laoo reports real Suzy is faster than Felix too. **No emulator number is a Suzy number** — only the Phase 1 harness on metal is
- [ ] `lynxboot.img` for whichever emulator
- [ ] Clone the cc65 blank project template, build unmodified
- [ ] `.lnx` header set to **1024-byte blocks / 256KB** — the homebrew standard. Wrong block size is the classic "boots in emulator, black screen on hardware" failure
- [ ] Copy to GameDrive SD, boot on the Mk2
- [ ] Obtain the **mains adapter** (9V 1A barrel) — six AAs last ~4 hours and you will not tolerate that during dev

**Gate:** unmodified template running on hardware. Do not write a line of real code before this.

---

## Phase 1 — Measurement harness (1 evening)

You cannot optimise what you cannot measure, and every cycle estimate in this conversation is extrapolation, not measurement. Some are probably wrong by 2×.

- [ ] Timer-based profiler: spare Mikey timer on a 1µs source, read before/after a section, report tick counts. **Start from jum's `sprite_tests.zip`** (AtariAge "Sprite Speed Tests") — it already measures Suzy draws in hblanks on hardware; and **laoo's `SuzyTiming`** (github.com/laoo/SuzyTiming) shows how much Suzy paints in N µs before an interrupt reclaims the bus, which is exactly the chunked-SPRGO question
- [ ] Raster bar: write a different value to palette entry 0 at section boundaries; the split position on screen shows visually where time goes. Ten minutes to implement, immediately readable
- [ ] On-screen frame time readout

**Gate:** you can print "this took N µs" for any block of code, on hardware.

---

## Phase 2 — Display characterisation (1 evening)

Answers questions that constrain art direction. **The 2-bit display mode is no longer load-bearing** (see Phase 5) — it is a curiosity test, not a gate.

- [ ] **Interpolation test.** Draw 1px lines, alternating-pixel checkerboards, 2px lines. Does the mod's scaler soften single pixels? Informs how thick map lines should read on screen
- [ ] **Refresh rate: 60Hz, confirm on metal.** The unit has a **BennVenn IPS** (no VGA port, IPS viewing angles). laoo's thread (AtariAge 2023–24): BennVenn IPS is tearing-free only in the **59–60Hz band**; McWill tears everywhere (least ~55Hz); every panel including the original shows video-DMA artefacts above 78Hz. So the answer is the spec's 60Hz setup (timer 0 = 158 @ 1µs, timer 2 = 104, PBKUP 41) and there is nothing to gain from 50 or 75. Run **laoo's `fps_test.lyx`** (in Downloads, source in `fps_src.zip`) once to confirm this panel's band, record it, move on. Tearing only matters for the rotating map anyway — the 3D view is static. All "fps" targets in this plan assume 60Hz
- [ ] **HBlank palette swap test.** Known to flicker or fail on LCD replacement mods (the original panel's slow response hid the artefacts). Test before Phase 8 relies on it
- [ ] Palette sweep — confirm the 12-bit range resolves cleanly on the modern panel
- [ ] *(Optional, 20 min)* 2-bit mode: set DISPCTL bit 2 low, fill a buffer by hand, look. **Mednafen does not emulate this mode** — its display loop always decodes 4-bit nibbles — so it can only be tested on metal. We don't depend on it

**Gate:** refresh rate chosen and recorded; HBlank palette verdict recorded.

---

## Phase 3 — THE SPIKE: one static BSP frame ⚠️

**This phase decides whether the project is viable.** Budget **4–6 weekends** — a from-scratch renderer in cc65 with hardware as the only source of truth is slower than it looks, and an honest estimate keeps the red gate from being rationalised as "one more weekend".

**Goal:** render one frame of one E1M1 sector cluster, from one fixed viewpoint, in portrait, and time it. Secondary goal: decide the screen layout (Phase 6).

### Step zero: run sage's demo (5 minutes)

`lynxmaze_22.zip` (AtariAge Luchsenstein thread, page 4, Nov 2015) is a working portrait-style STRETCH/TILT wall renderer. Put it on the GameDrive **before writing any code**. It answers "does the trick work on this hardware" and "does holding the Lynx this way feel acceptable" for free. Ask for the source if it isn't in the zip.

### Approach: portrait, one sprite per wall segment

Suzy draws a sprite one *row* at a time, and two registers apply per row: **STRETCH** (added to the row width every row) and **TILT** (added to the row's start position every row). One sprite therefore draws a trapezoid whose parallel sides are horizontal *in buffer space*. Hold the console vertically and buffer rows are **screen columns** — so a perspective wall (near edge tall, far edge short, top edge sloping) is **one sprite**:

| SCB field | Meaning in portrait | Computed from |
|---|---|---|
| HPOS, VPOS | top of the near edge; which screen column the seg starts at | projected endpoint 0 |
| HSIZ | wall height at the near edge (in buffer X) | 1 / depth₀ |
| STRETCH | height change per screen column | (h₁ − h₀) / columns |
| TILT | top-edge slope per screen column | (top₁ − top₀) / columns |
| VSIZ | screen columns per texture column | columns / texture width — constant along the seg (affine) |
| Palette | distance / light shading | sector light, depth |

This is what Carmack meant by holding the Lynx vertically "to make efficient use of the scaling hardware for column stretching" (via 108 Stars, AtariAge 2013), and it's what Android78 describes and sage demonstrated on page 4 of the same thread. Android78 *also* built the landscape per-column-SCB version, so both are proven; portrait is simply cheaper.

**Texture storage falls out naturally:** a source line = one screen column, so a texture is stored with its *columns* as sprite lines — i.e. the texture image rotated 90°, packed as an ordinary 2bpp sprite. 32×64 → **~550 bytes**, not the 1–4KB the landscape strips needed.

**Floors and ceilings are the same trick with a 1×1 source.** Under a seg, each screen column's floor span runs from the wall's bottom edge (linear along the seg) to the screen edge (fixed). Linearly varying start + linearly varying width = TILT + STRETCH on a solid-colour pixel. **One sprite for the floor and one for the ceiling per seg.** Different sector heights and colours fall out for free; no visplane/span logic.

### Cost model

Real-hardware measurements (jum, AtariAge "Sprite Speed Tests", July 2026, Lynx II; 1 hblank ≈ 159µs at 60Hz):

| Measured | hblanks | ≈ time | Implication |
|---|---|---|---|
| Full-screen 160×102 4bpp sprite, no collision | 24 | 3.8ms | **~0.23µs per destination pixel** |
| Same, 2bpp source | 20 | 3.2ms | 2bpp textures are ~15% cheaper to draw as well as smaller |
| Same, with collision buffer writes | 39 | 6.2ms | collision costs +60% → **nocollide, always** |
| 1×1 sprite scaled to full screen (CLS) | 19 | 3.0ms | the floor/ceiling fill cost, and the CLS cost |
| 160×1 scaled to full screen | 23 | 3.7ms | scaling re-reads source per destination line — cost tracks *screen* pixels |
| 8×102 scaled to full screen | 19 | 3.0ms | horizontal (along-row) scaling saves source reads |
| Long SCB (HVST + palette) vs short | 25 vs 23 | | per-sprite overhead is small; a palette per seg is affordable |
| Ten 20×102 sprites from a 160-wide source | 74 | 11.7ms | a source wider than its output still costs reads — clip segs, don't rely on Suzy to discard |

Emulators are wrong here in both directions (Handy/Mednafen ~2× slow at scale 1, faster than hardware when downscaling), so these are the numbers to plan against until Phase 1 replaces them.

Applied to a typical E1M1 view of ~25 visible segs in a 102×100 window:

| | Portrait (this plan) | Landscape strips (fallback) |
|---|---|---|
| Wall sprites | ~25 | 40 (4-wide) – 160 (1-wide) |
| Floor + ceiling sprites | ~50 | 80–320 |
| **SCBs per frame** | **~75** | **120–480** |
| Suzy pixel time (same pixels either way, ~10K px) | ~2.3ms | ~2.3ms |
| Suzy SCB overhead @ ~4µs | ~0.3ms | 0.5–2ms |
| **Suzy total with 2–3× painter's overdraw** | **~6–8ms** | ~7–13ms |
| CPU: projection + SCB build | ~25 segs × 2 endpoints + 2 divides + ~40 bytes of SCB → **~5ms** in cc65 | ~120 × per-strip projection + SCB → ~11ms+ |
| Texture RAM (32×64 @ 2bpp) | **~550 bytes** | 1–4KB |

Suzy is not the constraint at any point. **The constraint is CPU: BSP traversal, the projection divides, and SCB emission in cc65.** Phase 3 times CPU and Suzy separately because they have separate fixes. The pure software rasteriser (~200ms before texture sampling) remains the last-resort fallback.

### Design consequences, all to be tested here

- [ ] **Near-plane clip before SCB emission.** STRETCH/TILT/HSIZ are 8.8 fixed point (HSIZ max ≈ 256×). A seg that passes close to or behind the camera produces absurd scale values and, per sage, "things tend to explode" — Suzy clips to the screen but does not protect its accumulators. Clip every seg to a near plane and to the view frustum *in world space* first; never hand Suzy an endpoint behind the eye
- [ ] **Subdivide long segs.** VSIZ is constant along a sprite, so texture stepping along the wall is affine per seg. Split segs longer than N columns (try 32) so the error stays invisible — this is the affine subdivision the original plan already accepted, now done per seg not per strip
- [ ] **Painter's order first.** BSP gives back-to-front for free; Suzy eats the overdraw. Only add occlusion clipping if the profiler says overdraw is the problem
- [ ] **SCB ring + chunked SPRGO.** ~75 SCBs × ~23 bytes ≈ 1.7KB — small enough to build whole, but chunk anyway (ring of ~16, SPRGO per chunk) so interrupts breathe. This *is* the §2 "chunk the renderer" requirement
- [ ] **Collision off** (`TYPE_NONCOLL` / `BACKNONCOLL`, or SPRSYS nocollide). Otherwise every sprite writes the collision buffer we've reclaimed and costs 60% more
- [ ] **Math unit ordering:** a seg's divides must complete and be read *before* the SPRGO that follows — the blitter clobbers pending math (landmine #3). Compute a chunk of segs, then blit
- [ ] **Field of view.** 102 columns across; horizontal FOV must narrow (try 60°) or walls stretch. Corridors read *more* Doom-like at a narrow FOV; open areas less so. Judge by eye against the desktop rasteriser
- [ ] **Floor/ceiling share and overdraw.** Portrait widens the vertical FOV, so more of the frame is flat floor/ceiling/sky. That is *cheaper* for Suzy (1×1 scaled fills: ~0.19µs/px vs ~0.23 textured) but it changes two things to measure: **overdraw** (painter's order paints far floors then covers them — instrument total pixels painted ÷ 16,320; the 2–3× in the cost table is a guess), and **the look** of large flat areas. Try the 102×100 window against taller and letterboxed variants (crop/zoom is the mitigation). Try a **two-tone floor** — a darker band near the far wall as a second trapezoid, one extra sprite per seg — as cheap depth cueing. E1M1 has outdoor areas: sky is a flat fill too
- [ ] **Layout test (feeds Phase 6).** Render the view into a 102×100 region and blit a placeholder map into the 102×60 strip below it. Hold the unit. Is the view big enough? Is the map useful at 102×60 (source 51×30)? Record the decision — it removes or keeps an entire page from the RAM budget and all of Phase 6's switching logic

### Steps

- [ ] **Minimal exporter first, never hand-craft.** A ~50-line `omgifol` script that dumps one E1M1 cluster to a binary blob with 16-bit fixed-point coords, no REJECT, no BLOCKMAP, using Doom's own nodes for now. This is stage 0 of the Phase 4 pipeline, not throwaway. **Nothing from the WAD is ever typed by hand**
- [ ] Texture converter: PNG → rotated 2bpp packed sprite (`sprpck` does the packing; we rotate first)
- [ ] BSP traversal — point-vs-partition sign tests. Cheap; it's a sorting structure and 6502s can sort
- [ ] Seg clipping (near plane + frustum) and subdivision
- [ ] Endpoint projection → HSIZ / STRETCH / TILT / VSIZ per seg; floor and ceiling SCBs derived from the same two endpoints
- [ ] SCB emission + chunked SPRGO
- [ ] **Time every stage separately** with the Phase 1 harness. Report CPU time and Suzy time as separate numbers
- [ ] Layout test (above)

**Gates:**

| Frame time | Verdict |
|---|---|
| <500ms | Green. Proceed as planned |
| 500ms–1.5s | Amber. Viable but tight. Profile: if CPU-bound, asm the projection and SCB build, precompute per-seg constants offline; if Suzy-bound (unlikely), cut overdraw with front-to-back clipping |
| >1.5s | Red. Stop and reconsider. Shrink the viewport (e.g. 102×64 with a static frame), or revisit whether E1M1-correctness can survive a simplified geometry format |

Also record: **peak RAM used by one cluster**, **texture RAM**, and **the layout decision**, against the §2 budget table.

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
- [ ] Emit the **hidden enemy navigation graph** (subsector adjacency) and per-sector floor heights for stepped movement — §8. Nothing grid-shaped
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

The screen that actually needs framerate, and the cheap one. Its size depends on the Phase 3 layout decision: a **102×60 strip** under the 3D view, or a **full 102×160 page** of its own. The technique is the same.

**No 2-bit display mode required.** Suzy's destination is always packed 4-bit nibbles (Mednafen's `WritePixel` is a nibble read-modify-write and nothing else exists), so it could never have blitted into a 2-bit page — but we don't need it to:

- [ ] Draw lines into a **half-resolution buffer that *is* the source data of a 2bpp literal sprite** — 51×30 (~0.5KB) for the strip, 51×80 (~1.3KB) for a full page. Every line is 1px in the small buffer and half as long → ~4× cheaper than drawing at full res
- [ ] Blit it **2× scaled into the 4-bit display buffer** (SPRHSIZ = SPRVSIZ = $0200). 1px source lines become 2px on screen — which also answers the interpolation worry from Phase 2
- [ ] Build the literal sprite header structure once at startup; overwrite only pixel bytes per frame
- [ ] **Double-buffer at the small-buffer level** (2 × source). The blit is the "flip": in the shared layout it lands in the *bottom* rows of the buffer at frame start, long before the DMA scan gets there, so no Lynx-side tearing and no second page
- [ ] Vertex list + edge indices so each vertex transforms once, not twice
- [ ] Bounding-box cull against the viewport before transforming
- [ ] sin/cos tables; Suzy multiply for the products
- [ ] Cohen–Sutherland clipping per segment
- [ ] Clear the small buffer with a CPU fill (≤1.3KB — trivial). The 2× blit overwrites its whole region so needs no clear

**Target:** full rotation at 30fps (60Hz ÷ 2). Measure it.

---

## Phase 6 — Page layout and screen switching

Two candidate layouts. **Phase 3's layout test picks one**; the plan carries both until then.

**Layout A — shared portrait screen (preferred if it reads well):**
```
one page         8160  (4-bit) = 102×100 cached 3D view + 102×60 live map/HUD strip
map source A     ~500  (2bpp literal, 51×30)
map source B     ~500
                -----
                ~9200   — no screen switching, no palette reloads, map always visible
```
- [ ] The 3D region is redrawn only when movement stops (or at 64-unit step boundaries); the map strip is re-blitted every other frame. Since the map is the movement control, seeing the 3D result update *while* you steer is a real argument for this layout
- [ ] Encounter screen: draw over the whole page; re-render the 3D view on exit (one slow frame nobody notices)
- [ ] One palette for everything — 16 pens shared between view, map and HUD. Art constraint; decide early

**Layout B — switched screens (fallback if the strip is too small to be useful):**
```
3D view          8160  (4-bit, cached)
map page         8160  (4-bit; the 2× blit target)
map source A    ~1300  (2bpp literal, 51×80)
map source B    ~1300
                -----
               ~18900
```
- [ ] Switch DISPADR in vblank off a timer 2 interrupt. DISPCTL never changes (everything is 4-bit), so no top/bottom depth-split failure mode
- [ ] Palette reload on each switch (32 bytes)
- [ ] **Encounter screen buffers:** during combat the 3D view isn't displayed, so reclaim its page and run the encounter at 16 colours there, double-buffered against the map page. Re-render the 3D view on combat exit

Either way:
- [ ] All buffer addresses **4-byte aligned** (DISPADR ignores low 2 bits)
- [ ] Invalidate the 3D cache only when a unit actually moves
- [ ] Vblank sync only removes tearing the *Lynx* introduces; the BennVenn IPS is clean at 60Hz (Phase 2), so hold 60

---

## Phase 7 — Encounter screen (engagement resolution)

**Not a real render, and not a menu.** It shows the dice resolving for choices already made on the map (see §8). Portrait: enemies as a row of sprites in the top two-thirds, the shrinking dice pile beneath, results text at the bottom.

- [ ] Backdrop from sector properties — wall texture, floor colour, light level — as a couple of large scaled sprites. Suzy's stretch does the perspective free
- [ ] Every enemy drawn into the engagement, blitted at whatever size reads well, independent of actual distance. 1v3 must fit; size by count
- [ ] Cost: a handful of blits, a few ms. Re-running BSP from a synthetic camera would be hundreds of ms *and look worse*, because a real render of an enemy across the room is a small ambiguous blob
- [ ] **Dice as the animation.** To-hit → to-wound → save, each stage a row of D6 sprites that resolve and drop out; ~0.3s per stage, whole engagement 5–10s, A button skips to the result
- [ ] **Transition:** palette fade (walk 16 entries toward black over 4–5 frames, redraw, walk back) or a blitter zoom — enemy sprite scaling up across a few frames. Either sells the cut as cinematic
- [ ] Reactions via hardware scaling: an attack lunge is one sprite with a changing size value, not a drawn sequence; palette flash on impact; dead enemies drop out of the row
- [ ] Budget **6–10 frames of art per unit type**; let scale, flip, position offset and palette do the rest
- [ ] Return actions: each surviving enemy resolves the same pipeline against the player; health/armour/ammo readout updates live

**Target:** ~15fps. Sprite blitting is the one thing this hardware is unambiguously fast at.

---

## Phase 8 — Art pipeline

- [ ] **2bpp wall textures.** Quarter the memory of 4bpp; the per-sprite pen palette decides which four of your sixteen screen pens they land on
- [ ] **Pen palettes do all shading.** Same texture data, darker palette for distant walls — with Suzy-drawn segs this is literally one SCB field per seg. Distance shading, wall variants, lit/unlit states — all from one copy of the data. On a 64KB machine this is the difference between three textures and twelve
- [ ] SPRCTL1 b3 (reuse palette) to skip reloads where possible
- [ ] Textures are stored **rotated 90°** as ordinary packed 2bpp sprites (a source line = one screen column in portrait). 32×64 ≈ 550 bytes; 8 wall types ≈ 4.5KB. `sprpck` packs; the pipeline rotates first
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

- [ ] Turn structure, AP economy, overwatch/jam rules — Space Hulk translated to proximity, see §8
- [ ] Fixed logic tic decoupled from render (steal Doom's architecture, not its 35Hz). Tic rate = the Phase 2 refresh ÷ 2 or ÷ 3 — never a number assumed in advance
- [ ] **Save format designed against the ~1KB EEPROM ceiling**, not retrofitted. Confirm which EEPROM type the build declares
- [ ] Cart streaming at turn boundaries
- [ ] Movement animation: 3–4 intermediate 3D frames at ~5fps, reads as a camera move

---

## 4. Risk register

| Risk | Phase | Mitigation |
|---|---|---|
| BSP frame >1.5s | 3 | Shrink viewport to 128×64 with static HUD; coarser subdivision; fewer columns |
| Suzy cost model wrong by >3× | 1/3 | Anchored to jum's hardware measurements (~0.23µs/px); residual risk is per-sprite overhead, unmeasured — Phase 1 isolates it. Fallbacks: landscape strips, then software affine |
| Portrait grip unacceptable over a long session | 3 | sage's demo answers this in 5 minutes before any code; turn-based needs no twitch input; Klax/Gauntlet III precedent |
| 8.8 fixed-point overflow in STRETCH/TILT/HSIZ ("things tend to explode") | 3 | Near-plane + frustum clip in world space before SCB emission; never emit an endpoint behind the eye |
| Narrow FOV at 102 columns hurts recognisability of open areas | 3 | Judge against desktop rasteriser; E1M1 is mostly corridors and rooms |
| Shared-screen map strip too small to be useful | 3/6 | Layout B (switched screens) — costs a page and the switching logic, nothing else |
| CPU side of the frame (BSP + divides + SCB emission in C) dominates | 3 | asm inner loops; precompute per-seg constants offline; llvm-mos if Phase 0 chose it |
| LCD mod tears at chosen refresh | 2 | BennVenn IPS is clean at 59–60Hz per laoo's thread; confirm with fps_test; hold 60 |
| Texture RAM over budget | 3/8 | 32×32 textures, fewer wall types; portrait already cut this to ~550 bytes each |
| RAM exhausted by level data | 3/4 | More aggressive offline merging; smaller clusters; stream per-room |
| Display interpolation softens 1px | 2 | Scaled 2× map buffer (already the plan) |
| HBlank palette tricks fail on LCD mod | 2/8 | Test in Phase 2; sky gradient is optional |
| Game-design decisions (§8) shift and invalidate pipeline output | 4 | Movement model is decided (stepped, proximity rules, hidden nav graph); remaining opens don't change formats |
| Music jitter from long blits | 9 | Chunked rendering (do this regardless) |
| Cycle estimates wrong by 2× | all | Phase 1 harness before anything else. Emulator Suzy timing is known-wrong in both directions — never quote it |

---

## 5. References

- **42Bastian's hardware appendix** — the register-level doc everyone actually uses
- **cc65 Lynx docs** — memory map, TGI driver, buffer addresses
- **atarilynxdev.net** — community wiki
- **AtariAge Lynx Programming forum** — where working music drivers and tooling get shared
- **Chocolate Doom source** — cleanest renderer reference
- **AtariAge "Sprite Speed Tests"** (jum, 2026) — the hardware Suzy numbers this plan uses; `sprite_tests.zip` attached
- **AtariAge "Suzy Timing"** (laoo, 2025) — github.com/laoo/SuzyTiming; also laoo's Felix emulator
- **AtariAge "How Lynx displays various framerates"** (laoo, 2023) — LCD-mod tearing per refresh rate; `fps_test.lyx` + source attached
- **AtariAge "Luchsenstein 3D"** (obschan, 2013) — Lynx raycaster in cc65 C + ~20% asm, 18–30fps on hardware. Page 4: Android78's STRETCH/TILT explanation and sage's `lynxmaze_22.zip` portrait wall demo — the direct precedent for Phase 3
- **GearLynx / Felix** — the emulators to iterate in
- **omgifol** — Python WAD library

---

## 6. Legal note

§1 makes E1M1's geometry non-negotiable, so **the level data is a derivative of copyrighted WAD content** — the engine source is GPL, the WADs are not, and the shareware WAD's licence forbids derivative works. Textures and art are redrawn from scratch (already forced by the pixel budget), which is fine. The **music** is the other exposed asset: Bobby Prince's compositions are copyrighted separately, and he has been notably active about it.

Resolution, and it fits the Phase 4 architecture exactly: **ship the engine and the converter, never the level data.** The player supplies their own `DOOM1.WAD`; `make maps` produces `level.bin`. Freedoom provides a redistributable WAD for CI and demos even though its maps differ. Same rule for music: convert on the user's machine, or ship an original score.

Fine for a personal build on your own cart regardless. Resolve before any public release.

---

## 8. Game design — decisions and what's still open

We are learning the hardware while we plan, so these are pinned only as far as they need to be for the pipeline's output formats (Phase 4). Everything here is provisional until the spike has been played with.

### Decided

- **Model: Space Hulk, translated to proximity — no grid.** A grid overlay would change the map screen and navigation in a way we don't want. Space Hulk's squares are only its unit of distance and adjacency; Doom already has one (map units, 64 = one Doom "square"). Every rule becomes a distance or a line-of-sight test:

  | Space Hulk | Here |
  |---|---|
  | Move 1 square = 1 AP | Step 64 units on the current heading = 1 AP; 45° turn cost to tune |
  | Adjacent → melee | Within ~64 units |
  | Range bands | Distance in units, bucketed short/long |
  | Clear squares = can see | BSP LOS trace between the two points |
  | Overwatch | Fires at anything that steps into LOS during the enemy turn; can jam |
  | Blips | Enemies outside LOS shown on the map as blips |

- **Movement: the map is the controller; the 3D view is the result.** Hold the d-pad and the **map scrolls and rotates smoothly at 30fps around a fixed player marker** — free heading, continuous position in Doom coordinates, collided against the BSP. "Steps" exist only as metering: **every 64 units travelled costs 1 AP**, and the 3D view re-renders when you stop (and at step boundaries during a long move, as the ~5fps intermediate frames from §1). Turning is free while stationary. The result *looks* like Dungeon Master stepping in the 3D window; the *input* never feels like it. The map stays a true Doom floorplan — no cells, no snapping
- **Enemy AI paths on a hidden navigation graph** emitted by the pipeline from subsector adjacency. The player never sees it, so it does not touch the map's feel. Phase 4 emits: nav graph, sector floor heights, and nothing grid-shaped
- **Attributes: Doom's four, nothing added.** Health = Wounds; Armour = Save (absorbs a share of damage and degrades — Doom already does this); Weapon = Strength / AP / Attacks (pistol 1 attack, shotgun several at short range, chaingun many at poor accuracy, rocket one huge blast); Ammo = the thing that makes firing a decision. Enemies each get Toughness, Wounds, weapon, behaviour — Doom's bestiary already is a roster (zombieman weak-ranged, imp medium, pinky fast melee-tough, baron boss)
- **Combat resolution: the Warhammer three-roll pipeline, all D6.** Roll to hit (per attack, vs skill) → roll to wound (per hit, Strength vs Toughness) → save (per wound, armour worsened by AP) → failed saves subtract Health. The pleasure is watching the pile of dice shrink stage by stage; show it
- **Engagements, not duels.** Declaring an attack — or being attacked — opens an engagement that draws in **every enemy with LOS to both parties**. Often 1v3 in an ambush room; that is the point of E1M1's layout
- **No choices inside the encounter. Keep it snappy.** Weapon and target were chosen on the map screen; the encounter screen is resolution only. Attacker fires first, dice resolve visibly with the target reacting, then every enemy drawn in takes its return action (melee if adjacent, fire if ranged), then back to the map. Five to ten seconds, skippable

### Still open

- Exact AP economy per turn, turn cost, overwatch and jam rules — tune in Phase 10 by playing
- **Units in the first-person view.** Enemies must appear in the 3D view (billboard sprites in painter's order between wall segs — the BSP already sorts them) or the view is scenery; blips-vs-visible follows LOS. Not costed yet
- ~~Squad or solo?~~ **Solo Doomguy vs squads.** One player unit, one viewpoint, one save image; the enemy side comes in groups, which is what makes engagements 1vN
- Level progression, save cadence, what a "mission" is on E1M1

---

## 7. The one-line summary

Build the measurement harness, then spike a single static BSP frame of E1M1 in portrait with Suzy drawing each wall segment as one stretched sprite, and time it. Everything else in this plan is contingent on that number.
