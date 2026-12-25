# XNet Parity Manifest (`PARITY.md`)

- **Upstream:** `https://github.com/McJtyMods/XNet`
- **Branch / Version:** `26.3_neo` (`26.3-10.0.4`)
- **Pinned Commit SHA:** `8ba5f863a30b9007c3c88b4a2e91cd2cfae2d846`
- **Upstream License:** MIT (`LICENSE-UPSTREAM`, blob `853b46db127831eb9f8e8a7a8576e41c98619be4`)
- **Standalone Compat Reference:** `https://github.com/McJtyMods/RFToolsBase` (`26.3_neo`, commit `575ae9383c8311caaa3240eecbdc8b26858bf522`, MIT, `LICENSE-RFTOOLSBASE`)
- **Target:** Standalone Marrow (`sdk: "^0.3.7"`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Resource namespace:** `xnet` (matches upstream `XNet.MODID`)

## Summary

| Surface | Upstream | Ported | Blocked | N/A | Notes |
|---|---:|---:|---:|---:|---|
| Blocks | 12 (24 item forms) | 25 | 0 | 0 | 5 colored blocks each for cable/connector/adv_connector + 9 other + standalone `xnet:machine_frame` |
| Items (total in tab) | 25 | 27 | 0 | 0 | 25 block-items + `connector_upgrade` + standalone `xnet:filter_module` (`terminal` & `xnet_manual` are unregistered in `26.3_neo`) |
| Creative tabs | 1 | 1 | 0 | 0 | `xnet:xnet` (`itemGroup.xnet`), icon `xnet:controller` |
| Data components | 6 | 7 | 0 | 0 | Canonical unwrapped `MCP1` (+ `marrow:mimic`, `marrow:energy`, `xnet:filter_module_data`) |
| Channel types | 4 (+ none) | 4 (+ none) | 0 | 0 | `xnet.item`, `xnet.fluid`, `xnet.energy`, `xnet.logic` (8 per controller) |
| Recipes | 37 | 39 | 0 | 0 | All 37 upstream (`#c:machine_frames`) + `machine_frame` + `filter_module` |
| Recipe advancements | 37 | 39 | 0 | 0 | All 39 migrated to `26.4.1` (`"recipes"` trigger field) |
| Loot tables | 11 | 25 | 0 | 0 | One per block; stateful blocks drop `MCP1` atomically via `suppress_vanilla_drops()` |
| Tags | 7 | 9 | 0 | 0 | 3 `xnet` item tags, 4 `minecraft` block tags, 2 `c` compat tags (`machine_frames`, `filter_modules`) |
| GUIs | 4 | 6 | 0 | 0 | Controller, Router, Wireless Router, Connector + Filter Module + Config (`OPEN_CONFIG`) |
| Copy/Paste (OS clipboard) | 2 | 0 | 2 | 0 | Full JSON encode/decode + in-session copy/paste + `Ui.set_clipboard` (`<=16 KiB`) work; external OS clipboard read (`Ui.get_clipboard`) and `>16 KiB` write (`Ui.set_clipboard_large`) await `GAP-XNET-01` (Pillar L / `GAP-BG2-02`) |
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
| `xnet:redstone_proxy` | Solid opaque redstone conductor, stone pickaxe tag, `2.0`, Metal | `done` | Matches upstream plain `Block`; note `hcRedstoneSetSided` notifies 2-hop neighbors on strong-power changes (minor P2 note in blocker doc) |
| `xnet:redstone_proxy_upd` | Solid opaque redstone conductor, stone pickaxe tag, `2.0`, Metal, `MBLX_NEIGHBOR_EVENT` | `done` | Loop-free (no proxy-to-proxy ping-pong) |
| `xnet:netcable_{blue,red,yellow,green,routing}` | 6-way `MBSP` `none\|cable\|block` + `waterlogged`, `1.0`, Metal, 64 `MSH2` shapes each | `done` | Exact 6-sprite multipart cap patterns; zero cross-color connect |
| `xnet:connector_{blue,red,yellow,green,routing}` | 6-way `MBSP` + `waterlogged`, `1.0`, Metal, 729 `MSH2` shapes, sided redstone, `PortBus` energy input, `MCP1` drop | `done` | Preserves `ConsumerId`, `name`, `enabled_mask`, `energy` on break |
| `xnet:advanced_connector_{blue,red,yellow,green,routing}` | Same as connector + `facingOverride`, 5t/10t speeds, higher RF/fluid caps, 12 `LogicFilter` gates + impulse | `done` | Single-face furnace UP/SIDE/DOWN verified |
| `xnet:facade` (full-cube & cutout mimic) | Full-cube non-occluding, `1.0`, Metal, `Gpu.set_block_mimic` (AO + biome tint), `marrow:retextured` item, peel-on-break | `done` | Verified live with biome-tinted `grass_block`, x-ray wireframe, peel-off, and reload |
| `xnet:facade` (non-full-cube mimic `VoxelShape`) | Upstream `GenericCableBlock.getShape` delegates to `mimic.getShape(world, pos, context)` for slabs/stairs/fences | `blocked:GAP-XNET-02` | `WorldWrite.set_block_imitate` currently exposes only `IMITATE_CLONE_ITEM \| IMITATE_DESTROY_PROGRESS`; awaits `IMITATE_SHAPE` (0 hook bits, 0 new opcodes) |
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
| `GuiController` `Up`/`Down` nav, search highlight (block & connector name), confirm-remove modal, two-step `Escape` | `done` | `Ctrl+C` / `Ctrl+V` wired |
| Copy/Paste connector & whole-channel JSON (OS clipboard read & `>16 KiB` write) | `blocked:GAP-XNET-01` | JSON codec + `calculate_matching_score` + `unsidedBlocks` + in-session copy/paste + `Ui.set_clipboard` (`<=16 KiB`) complete; awaits `Ui.get_clipboard` and `Ui.set_clipboard_large` (`GAP-BG2-02` / Pillar L) |
| Persistence (`XNSV` v1, CRC-32, `BlobId`/`NetworkId`/`ConsumerId`, `MCP1` pinning, no ghost screens) | `done` | Fail-closed on truncation, bad header, or CRC mismatch |
| Cross-mod `PortBus` interop (`storagedrawers`, `theoneprobe`, `functionalstorage`) | `done` | `port_sync_state` mirrors live RF/FE for `The One Probe` |
| Non-applicable external-mod hooks (`Forestry`, `RFToolsControl`, `RFTools StorageScanner`, `Patchouli`, `WAILA`) | `n/a` | Optional third-party mods not present in standalone Marrow |

## 3. Verification Receipts (MC `26.4.1`, `snap-a9c13590`)

- **Row totals (Sections 1-2):** `26` done, `2` blocked (`GAP-XNET-01`, `GAP-XNET-02`), `1` n/a.
- **Static check:** `marrow check . --strict-wiring` passed (`1` package, `12` edges, `0` cycles, `0` upward deps, `0` violations).
- **Unit & property tests:** `marrow test .` passed `12/12` (including `@budget(max_heap_allocs: 0)`, 1,000-step conservation fuzz, 500-click inventory conservation, `XNSV` v1 CRC-32, and `SimHost` lifecycle).
- **Live E2E (`--strict-input --strict-logs --require-runtime`, `0` traps, `0` quarantined):**
  - `tests/e2e/01_full_gameplay_720p.json` (`1280x720`, `guiScale: 2`, `relaunch=true`): `497/497` passed.
  - `tests/e2e/02_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`): `75/75` passed.
  - `tests/e2e/03_coload_portbus_720p.json` (`xnet` + `storagedrawers` + `functionalstorage` + `theoneprobe`): `305/305` passed.
  - `tests/e2e/04_coload_top_energy_720p.json` (`xnet` + `theoneprobe`): `32/32` passed.
- **Release status:** `BLOCKED_ON_CORE` (untagged) pending `GAP-XNET-01` (OS clipboard read / `> 16 KiB` write) and `GAP-XNET-02` (`IMITATE_SHAPE` for non-full-cube facade mimics).
