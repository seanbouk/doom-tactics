# Doom Tactics

A turn-based tactics game for the **Atari Lynx**, rendered with a BSP engine on Doom map geometry.

The gameplay is Warhammer-lineage tactics; the geometry is Doom's. E1M1 must be recognisable and correct when you stand in it.

**Status:** planning — nothing built yet.

## Project plan

Everything about scope, architecture, rendering budgets, toolchain and legal considerations lives in the project plan:

➡️ [`lynx-bsp-tbs-project-plan.md`](./lynx-bsp-tbs-project-plan.md)

## Target

- **Hardware:** Atari Lynx Mk2 (LCD mod), RetroHQ GameDrive flashcart
- **Toolchain:** cc65 (`lynx` target) + 6502 asm, Mednafen for iteration, real hardware for truth
