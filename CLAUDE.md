# Doom Tactics — working notes for Claude

**Source of truth:** `lynx-bsp-tbs-project-plan.md`. Read it before doing anything; every decision so far is in it (§8 for game design, Phase 3 for the renderer approach). Update the plan, don't fork it into other docs.

**Status (Aug 2026):** planning complete, nothing built. Paused while a mains adapter for the Lynx is sorted. Next physical steps are Phase 2's `fps_test.lyx` and Phase 3's step-zero `lynxmaze_22.lnx` on the GameDrive, then Phase 0 toolchain setup.

**Hardware:** Lynx Mk2, BennVenn IPS LCD mod (no VGA port), RetroHQ GameDrive. Refresh target is 60Hz because the IPS is only tearing-free at 59–60Hz.

**Non-negotiables agreed with Sean:**
- Portrait orientation; one Suzy sprite per wall segment (STRETCH/TILT). Landscape strips and software rasterising are fallbacks only.
- No grid, ever — the map is a true Doom floorplan and is the movement control (smooth scroll/rotate). Steps are AP metering only.
- Nothing from the WADs is ever hand-authored; the pipeline generates everything.
- No level data or music shipped — user supplies their own WAD; converter runs locally.
- Encounter screen has no choices inside it; keep it snappy.
- Big plan changes (renderer approach, orientation) get researched against hardware measurements before being written in; emulator Suzy timing is never quoted as fact.

**Repo conventions:** `reference/` holds other people's binaries/sources (gitignored; index in `reference/README.md`). Files are LF. Commit and push after each plan revision.

**Fetching AtariAge:** forums.atariage.com returns 403 to Claude's fetcher regardless of URL. Ask Sean to save the thread pages as PDF into Downloads; extract text with `pypdf`.
