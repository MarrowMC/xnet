# XNet Parity Manifest (`PARITY.md`)

- **Upstream:** `https://github.com/McJtyMods/XNet`
- **Branch / Version:** `26.3_neo` (`26.3-10.0.4`)
- **Pinned Commit SHA:** `8ba5f863a30b9007c3c88b4a2e91cd2cfae2d846`
- **Upstream License:** MIT (`LICENSE-UPSTREAM`, blob `853b46db127831eb9f8e8a7a8576e41c98619be4`)
- **Standalone Compat Reference:** `https://github.com/McJtyMods/RFToolsBase` (`26.3_neo`, commit `575ae9383c8311caaa3240eecbdc8b26858bf522`, MIT, `LICENSE-RFTOOLSBASE`)
- **Target:** Standalone Marrow (`sdk: "^0.3.8"`, `include_c_tags: true`, requires `v0.3.9+`, verified on `40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Resource namespace:** `xnet` (matches upstream `XNet.MODID`)

## Summary

| Surface | Upstream | Ported | Blocked | N/A | Notes |
|---|---:|---:|---:|---:|---|
| Blocks | 12 (24 item forms) | 25 | 0 | 0 | 5 colored blocks each for cable/connector/adv_connector + 9 other + standalone `xnet:machine_frame` |
| Items (total in tab) | 25 | 27 | 0 | 0 | 25 block-items + `connector_upgrade` + standalone `xnet:filter_module` (`terminal` & `xnet_manual` are unregistered in `26.3_neo`) |
| Creative tabs | 1 | 1 | 0 | 0 | `xnet:xnet` (`itemGroup.xnet`), icon `xnet:controller` |
| Data components | 6 | 7 | 0 | 0 | Canonical unwrapped `MCP1` (+ `marrow:mimic`, `marrow:energy`, `xnet:filter_module_data`) |
| Channel types | 4 (+ none) | 4 (+ none) | 0 | 0 | `xnet.item`, `xnet.fluid`, `xnet.energy`, `xnet.logic` (8 per controller) |
| Recipes | 37 | 39 | 0 | 0 | All 37 upstream (`#c:machine_frames`) + `machine_frame` + `filter_module`; `include_c_tags: true` |
| Recipe advancements | 37 | 39 | 0 | 0 | All 39 migrated to `26.4.1` (`"recipes"` trigger field) |
| Loot tables | 11 | 25 | 0 | 0 | One per block; stateful blocks drop `MCP1` atomically via `suppress_vanilla_drops()` |
| Tags | 7 | 9 | 0 | 0 | 3 `xnet` item tags, 4 `minecraft` block tags, 2 `c` compat tags (`machine_frames`, `filter_modules`) |
| GUIs | 4 | 6 | 0 | 0 | Controller, Router, Wireless Router, Connector + Filter Module + Config (`OPEN_CONFIG`) |
| Copy/Paste (OS clipboard) | 2 | 2 | 0 | 0 | Real OS clipboard via `Ui.get_clipboard` / `Ui.set_clipboard_large` up to `2 MiB`, chunked `32 KiB` C2S/S2C transport, fail-closed JSON validation |
| Commands | 1 active (+3 legacy) | 5 | 0 | 0 | `/xnet config`, `check`, `rebuild`, `dump`, `testsetup [pos]` (Brigadier `MCMD`) |
| Config options | 22 | 22 | 0 | 0 | All 20 int + 1 bool + `unsidedBlocks` list, exact defaults & ranges |
| Sounds / Entities / Fluids / Worldgen / Keybinds | 0 | 0 | 0 | 0 | Upstream registers none |
| Locales | 2 | 2 | 0 | 0 | `en_us.json`, `ko_kr.json` |

## 1. Blocks & Items

| ID | Properties / Behavior | Status | Notes |
|---|---|---|---|
| `xnet:controller` | `facing` (6-way), `error` (bool), iron pickaxe, `2.0`, Metal, animated 32x256 front, 8 channels, 4 filter slots, `PortBus` energy+item, `MCP1` drop | `done` | `error=true` when 2+ controllers share a blob; halts ticking |
| `xnet:router` | `facing` (6-way), `error` (bool), iron pickaxe, `2.0`, Metal, published channel mappings, `MCP1` drop | `done` | `error=true` when distinct published channels `> maxPublishedChannels` |
| `xnet:wireless_router` | `facing` (6-way), `error` (bool), iron pickaxe, `2.0`, Metal, `publicAccess`, `PortBus` energy, `MCP1` drop | `done` | `error=true` when missing valid antenna stack; ticks every 10t |
| `xnet:antenna_base` | Non-occluding cutout, iron pickaxe, `2.0`, Metal, `MSH2` stepped base + mast | `done` | Converted from `antenna_base.obj` to vanilla JSON |
| `xnet:antenna` | `facing` (4-way), non-occluding cutout, iron pickaxe, `2.0`, Metal, `MSH2` | `done` | 1 = Tier 1 (`100`), 2 = Tier 2 (`500`); converted from `antenna.obj` |
| `xnet:antenna_dish` | `facing` (4-way), non-occluding cutout, iron pickaxe, `2.0`, Metal, `MSH2` | `done` | Infinite / cross-dimension; converted from `antenna_dish.obj` |
| `xnet:redstone_proxy` | Solid opaque redstone conductor, stone pickaxe tag, `2.0`, Metal | `done` | Matches upstream plain `Block`; note `hcRedstoneSetSided` sends 2-hop updates on strong-power changes |
| `xnet:redstone_proxy_upd` | Solid opaque redstone conductor, stone pickaxe tag, `2.0`, Metal, `MBLX_NEIGHBOR_EVENT` | `done` | Loop-free (no proxy-to-proxy ping-pong); verified live lighting `redstone_lamp` |
| `xnet:netcable_{blue,red,yellow,green,routing}` | 6-way `MBSP` `none\|cable\|block` + `waterlogged`, `1.0`, Metal, 64 `MSH2` shapes each | `done` | Exact 6-sprite multipart cap patterns, capped arm ends (`cullface`), zero cross-color connect |
| `xnet:connector_{blue,red,yellow,green,routing}` | 6-way `MBSP` + `waterlogged`, `1.0`, Metal, 729 `MSH2` shapes, sided redstone, `PortBus` energy input, `MCP1` drop | `done` | Preserves `ConsumerId`, `name`, `enabled_mask`, `energy` on break |
| `xnet:advanced_connector_{blue,red,yellow,green,routing}` | Same as connector + `facingOverride`, 5t/10t speeds, higher RF/fluid caps, 12 `LogicFilter` gates + impulse | `done` | Single-face furnace UP/SIDE/DOWN verified live |
| `xnet:facade` (full-cube & cutout mimic) | Non-occluding (`MBLX_EMPTY_OCCLUSION`, `BLK_NO_SUFFOCATE`), `1.0`, Metal, `Gpu.set_block_mimic` (AO + biome tint), `marrow:retextured` item, peel-on-break | `done` | Verified live with biome-tinted `grass_block`, x-ray wireframe, peel-off, and reload |
| `xnet:facade` (non-full-cube mimic `VoxelShape`) | `WorldWrite.set_block_imitate` with `IMITATE_SHAPE \| IMITATE_COLLISION_SHAPE`, synced to clients and restored on reload | `done` | Verified live for `oak_slab` (`y=64.5`), `oak_stairs` (`y=64.5`/`65.0`), and `oak_fence` (4x4 outline, side pass-through, horizontal stop `z=5.75`) before & after reload; `>1.0`-tall vertical drop edge case filed as `MarrowMC/marrow#827` (no `xnet` change needed) |
| `xnet:machine_frame` | Solid opaque, iron pickaxe, `2.0`, Metal, `#c:machine_frames` | `done` | Standalone MIT RFToolsBase compatibility |
| `xnet:connector_upgrade` | Max stack 64, in-place upgrade preserving `ConsumerId`, name, sides, energy, facade, channel settings | `done` | Consumes 1 in Survival, 0 in Creative; added to creative tab |
| `xnet:filter_module` | Max stack 1, 30 ghost slots, tags, BL/Dmg/NBT/Mod, sneak-RMB container copy, `#c:filter_modules` | `done` | Standalone MIT RFToolsBase compatibility for Controller slots 1-4 |

## 2. Channels, Routing, and Mechanics

| Feature | Status | Notes |
|---|---|---|
| `xnet.item` (Priority / Round-Robin, Ins/Ext, Single/Stack/Count, First/Rnd/Order, speed, `#`, Pri, BL/Tag/Dmg/NBT, 18 ghost slots, Filter 1-4) | `done` | Includes `26.3-10.0.4` #654/#655 RR fix, #643/#646 sided face fix, `26.3-10.0.3` remote-controller filter slot fix, atomic rollback |
| `xnet.fluid` (Priority / Round-Robin, Ins/Ext, speed, Pri, Rate, Min/Max, bucket ghost filter) | `done` | `PortBus` `PORT_DOMAIN_FLUID` (dynamic & static), `VCAT` fluid-bucket mapping |
| `xnet.energy` (Priority, Ins/Ext, Rate, Min/Max, connector buffer, push + pull, self-powering) | `done` | `PortBus` `PORT_DOMAIN_ENERGY`, avoids `StateLease` re-entry on own machines |
| `xnet.logic` (16 colors, 4-color AND gate, `RSMode` 4 modes, 4 sensors x 5 modes x 6 ops, 12 `LogicFilter` gates + impulse, unloaded retention) | `done` | `@budget(max_heap_allocs: 0)` on `apply_logic_filter`, `check_rs_and_color`, `schedule_step` |
| Router (single-router 6-net bridge, wired routing network, `maxPublishedChannels` error, loop prevention) | `done` | Deduplicated via `visited_ch` and `visited_routers` |
| Wireless Router (Tier 1/2/Dish, cross-dimension, mutual `inRange`, public/private owner, 10t broadcast, 40t expiry, RF cost) | `done` | Verified in unit tests and live E2E |
| `CableWorldRenderer` x-ray wireframe (20-block radius, held cable/connector/facade, sneaking toggle) | `done` | `Gpu.line_draw` + `BEAM_NO_DEPTH` |
| Double-click 5-second block highlight from `GuiController` | `done` | `HIGHLIGHT_TICKS = 100`, `BEAM_NO_DEPTH` pulsing box |
| `GuiController` `Up`/`Down` nav, search highlight (block & connector name), confirm-remove modal, two-step `Escape` | `done` | `Ctrl+C` / `Ctrl+V` wired to real OS clipboard |
| Copy/Paste connector & whole-channel JSON (OS clipboard up to `2 MiB`) | `done` | `Ui.get_clipboard` (256 KiB chunked read) + `Ui.set_clipboard_large`, `32 KiB` paced `PasteChunk`/`JsonClipChunk` transport, `calculate_matching_score`, `unsidedBlocks`, `controllerMaxPaste`, fail-closed malformed JSON; verified live with `21,322 B` channel copy/paste and `not-json{` rejection |
| Persistence (`XNSV` v1, CRC-32, `BlobId`/`NetworkId`/`ConsumerId`, `MCP1` pinning, no ghost screens) | `done` | Fail-closed on truncation, bad header, or CRC mismatch; optional `SAVE_FLAG_PENDING_DROPS` (`1`) retry queue omitted when empty |
| Cross-mod `PortBus` interop (`storagedrawers`, `theoneprobe`, `functionalstorage`) | `done` | `port_sync_state` mirrors live RF/FE for `The One Probe`; verified live across all 4 mods |
| Non-applicable external-mod hooks (`Forestry`, `RFToolsControl`, `RFTools StorageScanner`, `Patchouli`, `WAILA`) | `n/a` | Optional third-party mods not present in standalone Marrow |

## 3. Verification Receipts (MC `26.4.1`, `snap-e7bb5f0f`)

- **Row totals (Sections 1-2):** `28/28` applicable `done`, `0` blocked, `0` remaining, `1` `n/a`.
- **Static check:** `marrow check . --strict-wiring` passed (`1` package, `12` edges, `0` cycles, `0` upward deps, `0` violations).
- **Unit & property tests:** `marrow test .` passed `14/14` (`161` `@budget(max_heap_allocs: 0)` annotations, 1,000-step conservation fuzz, 500-click inventory conservation, `XNSV` v1 CRC-32, `> 32 KiB` and `300,000 B` clipboard + chunked codec + malformed-JSON fail-closed, slab/stair/fence `IMITATE_SHAPE | IMITATE_COLLISION_SHAPE` reload, and `SimHost` lifecycle).
- **Live E2E (`--strict-input --strict-logs --require-runtime`, `0` traps, `0` quarantined, `1,471/1,471` total):**
  - `tests/e2e/01_full_gameplay_720p.json` (`1280x720`, `guiScale: 2`, `relaunch=true`): `497/497` passed.
  - `tests/e2e/02_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`): `75/75` passed.
  - `tests/e2e/03_coload_portbus_720p.json` (`xnet` + `storagedrawers` + `functionalstorage` + `theoneprobe`): `305/305` passed.
  - `tests/e2e/04_coload_top_energy_720p.json` (`xnet` + `theoneprobe`): `32/32` passed.
  - `tests/e2e/05_clipboard_and_facade_shapes_720p.json` (`1280x720`, `guiScale: 2`, `relaunch=true`): `562/562` passed.
  - 4-mod `/xnet testsetup 0 64 0` co-load re-test (post-`#806`): `26/26` and `21/21` passed (`0` `PORT_MIRROR_PUBLISH_FAIL`).
- **`v0.0.2` conservation receipts (`snap-40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`):**
  - `marrow check . --strict-wiring`: passed (`1` package, `12` edges, `0` cycles, `0` upward deps, `0` violations).
  - `marrow test .`: `16/16` passed (adds `conservation_pending_drops_save_roundtrip_and_flags` and `conservation_faults_break_cancel_meta_invalid_and_max_stack`).
  - `marrow fuse --compile --release`: `2,759,424 B`, `744` assets (`320 c:*` tags), `0` warnings.
  - `marrow fuzz`: `0` violations and `0` traps across CI seed `0x6D6172726F77` (`200x100`, `fault_rate=0.05`, both `auto` and `strict` oracles; down from `13` violations on `v0.0.1`), stress seed `0xC0FFEE1234567890` (`200x100`, `fault_rate=0.25`), and all `9/9` saved local and CI `repro-*.json` replays.
  - `tests/e2e/06_conservation_sanity_720p.json` (`1280x720`, `guiScale: 2`, `relaunch=true`, `--strict-input --strict-logs --require-runtime`): `202/202` passed (`0` traps, `0` quarantined).
- **`v0.0.3` tool-tier and placement-facing receipts (`snap-40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`):**
  - `marrow check . --strict-wiring`: passed (`1` package, `12` edges, `0` cycles, `0` upward deps, `0` violations).
  - `marrow test .`: `17/17` passed (adds `block_min_tool_tiers_and_machine_placement_facing` auditing all 25 blocks and `facing_from_entity`).
  - `marrow fuse --compile --release`: `2,763,520 B`, `744` assets (`320 c:*` tags), `0` warnings.
  - `marrow fuzz`: `0` violations and `0` traps on CI seed `0x6D6172726F77` (`200x100`, `fault_rate=0.05`) and stress seed `0xC0FFEE1234567890` (`200x100`, `fault_rate=0.25`).
  - `tests/e2e/07_tool_tier_and_facing_720p.json` (`xnet` + `theoneprobe` `v0.0.1`, `1280x720`, `guiScale: 2`, `--strict-input --strict-logs --require-runtime`): `119/119` passed (`0` traps, `0` quarantined).
- **Release status:** `SHIPPED` (`v0.0.3` pre-release, staged for Marrow `v0.3.9`).
