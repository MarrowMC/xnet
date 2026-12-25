# XNet (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room Marrow port of [McJtyMods/XNet](https://github.com/McJtyMods/XNet) (`26.3-10.0.4`, commit `8ba5f863a30b9007c3c88b4a2e91cd2cfae2d846`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with McJty, McJtyMods, or Mojang Studios.

XNet connects machines, chests, tanks, and redstone blocks with one cable that carries up to 8 independent channels of items, fluids, energy, and logic.

## Features

- **5 isolated cable colors:** Blue, Red, Yellow, Green, and Routing network cables, connectors, and advanced connectors. Adjacent colors never cross-connect. All cables and connectors are waterloggable and chunk-baked with exact straight, corner, T, cross, and end-cap textures.
- **8 channels per Controller:**
  - **Item:** Priority or Round-Robin (skips rejecting destinations cleanly), Insert/Extract, Single/Stack/Count, First/Rnd/Order, speeds `10..200` ticks (`5..200` on Advanced), keep/limit `#` count, priority, 18 ghost filter slots, Blacklist, Tag, Damage, and exact NBT/component (`MCP1`) matching, plus 4 numbered Controller Filter Module slots (`1..4`).
  - **Fluid:** Priority or Round-Robin, Insert/Extract, speeds `20..400` ticks (`10..400` on Advanced), rate (`1000` / `5000` mB default), min/max thresholds, and bucket/fluid ghost filter via Marrow `PortBus`.
  - **Energy:** Priority-ordered Insert/Extract, rate (`10,000` / `100,000` FE/t default), min/max thresholds, internal connector buffer (`50,000` / `500,000` FE), and both pushed and pulled `PortBus` energy (including powering XNet Controllers and Wireless Routers directly).
  - **Logic:** 16 logic colors (`OFF` + 15 colors), 4-slot AND-mask gating on every connector, `RSMode` (`Ignored`, `Off`, `On`, `Pulse`), 4 sensors per connector (`Off`, `Item`, `Fluid`, `Energy`, `Rs` with `=`, `!=`, `<`, `>`, `<=`, `>=` and unloaded-chunk color retention), and 12 output gates on Advanced Connectors (`Direct`, `Inverted`, `Or`, `And`, `Nor`, `Nand`, `Xor`, `Xnor`, `Latch`, `Counter`, `Timer`, `Static`) with optional pulse/impulse duration (`1..9999` ticks).
- **Advanced Connectors & Upgrade Kit:** Access any face of a sided block (such as a furnace's top, side, and bottom) from a single attached connector. Right-click a normal connector with a Connector Upgrade Kit to upgrade it in place while keeping its `ConsumerId`, name, enabled sides, energy, facade, and channel settings.
- **Facades:** Right-click any non-air block to copy its `BlockState`, then right-click a cable or connector to hide it with full vanilla ambient occlusion, lighting, biome tint (such as `grass_block`), and imitated outline and collision shapes for slabs, stairs, and fences. Hold any cable, connector, or facade to see hidden cables through blocks. Breaking a facaded cable or connector removes only the facade and leaves the network intact.
- **Routers & Wireless Routers:** Publish named channels across up to 6 local networks on one Router, link multiple Routers with Routing cables (default cap `32` published channels, loop-safe), or bridge networks wirelessly using an Antenna Base with 1 Antenna (Tier 1, `100` blocks), 2 Antennas (Tier 2, `500` blocks), or an Antenna Dish (infinite, cross-dimension), with public or owner-private scoping.
- **Redstone Proxies:** Both `redstone_proxy` and `redstone_proxy_upd` (updating) for clean redstone sensing and output.
- **Standalone RFToolsBase compatibility:** Bundles `xnet:machine_frame` (tagged in `#c:machine_frames`, with optional `rftoolsbase:machine_frame` and `rftoolsbuilder:machine_frame` entries) and `xnet:filter_module` (tagged in `#c:filter_modules`, 30 ghost slots, tags, Blacklist/Damage/NBT/Mod toggles, sneak-right-click container copy) using their MIT RFToolsBase recipes so every block and filter slot is craftable standalone in Survival.
- **Native Minecraft GUIs, Clipboard & Config:** 6 crisp, integer-snapped pixel-art screens (Controller, Router, Wireless Router, Connector, Filter Module, and Config via Mod Menu or `/xnet config`, including a one-click `0 FE Mode` preset for vanilla-only packs). Supports real OS clipboard JSON copy and paste for connectors and whole channels up to `2 MiB` (`CC`, `C`, `Paste`, `Ctrl+C`/`Ctrl+V`, chunked network transfer, and fail-closed validation).

## Commands

- `/xnet config` (level 0): Open the XNet configuration screen.
- `/xnet check` (level 2): Verify network graph invariants and report counts and error states.
- `/xnet rebuild` (level 2): Rebuild all cable blobs, indices, and router counts.
- `/xnet dump` (level 2): Print a concise summary of active blobs and controllers.
- `/xnet testsetup [x y z]` (level 2): Build a standalone, pre-charged wireless smelting and sorting test network in a clear `18 x 4 x 5` area.

## License and Credits

Licensed under the MIT License (`LICENSE`). Original XNet mod and assets by **McJty** and XNet contributors (`LICENSE-UPSTREAM`). Standalone Machine Frame recipe and Filter Module texture/recipe from **McJtyMods/RFToolsBase** (`LICENSE-RFTOOLSBASE`). See `THIRD_PARTY_NOTICES.md` for full provenance and exclusions, and `PARITY.md` for the complete feature matrix.
