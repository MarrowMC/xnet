# Changelog

## 2026-12-28 v0.0.4

### Highlights

- Fluids are counted correctly when they move between this mod and other mods. Before, amounts could be off by a factor of 81. ([#8](https://github.com/MarrowMC/xnet/pull/8))
- Energy moves between XNet and mods that use the common energy type of Marrow. ([#8](https://github.com/MarrowMC/xnet/pull/8))
- Connectors find ports of other mods that belong to no single side. ([#8](https://github.com/MarrowMC/xnet/pull/8))

**Full Changelog**: https://github.com/MarrowMC/xnet/compare/v0.0.3...v0.0.4

## 2026-12-26 v0.0.3

### Highlights

- Fixes duplicate `needs_stone_tool` synthesis on iron-tier XNet blocks (so The One Probe shows `Pickaxe (level Iron)` instead of `Pickaxe (level Stone Iron)`).
- Fixes Controller, Router, and Wireless Router placement facing when placed while looking down (such as pitch `39` on the same floor level) to match upstream `McJtyLib` `OrientationTools.getFacingFromEntity`.

### Blocks and Placement

#### Bug fixes

- **Block harvest tool tiers (`defs.blood`):** Updated `BlockDef.min_tool_tier` to match Marrow's `0` hand / `1` wood / `2` stone / `3` iron / `4` diamond scale and XNet's `needs_*_tool.json` tags. All 8 iron-tier blocks (`controller`, `router`, `wireless_router`, `antenna_base`, `antenna`, `antenna_dish`, `facade`, `machine_frame`) now use `3` (was `2`), and all 17 stone-tier blocks (`redstone_proxy`, `redstone_proxy_upd`, and all 15 cables/connectors/advanced connectors) now use `2` (was `1`).
- **Machine placement facing (`ids.blood`, `hooks.blood`):** Added `facing_from_entity` matching upstream `McJtyLib` `26.3_neo` `OrientationTools.getFacingFromEntity` (6-way `facing`, choosing `up` or `down` only when within 2 blocks horizontally and strictly above/below the block by eye height, otherwise the opposite of the player's horizontal yaw). Removed the `face_opposite(ev.face)` fallback on player placement that could overwrite a newly placed Controller, Router, or Wireless Router to `facing=down` (front buried in the floor) when the chunk mirror lagged `setPlacedBy`, and synced the resolved `facing` immediately on placement.

## 2026-12-26 v0.0.2

### Highlights

- Closes all 13 `marrow fuzz` item conservation violations (`11` `self_drop_mismatch`, `1` `retained_unrecovered`, `1` `void`) found by the Marrow `v0.3.9` registry conservation gate on `xnet@0.0.1`.
- Targets Marrow `v0.3.9` (`sdk: "^0.3.8"`, `include_c_tags: true`, `SDK_SCHEMA_HASH` `0x4300B5E946B6B30F`) on standalone vanilla Minecraft `26.4.1`.

### Item Conservation and Persistence

#### Bug fixes

- **Fail-closed stateful block breaks and facade peels:** Breaking Connectors, Advanced Connectors, Controllers, Routers, Wireless Routers, or peeling Facades now interns `MCP1` metadata and calls `WorldWrite.drop_item_ex` before removing the block or suppressing vanilla drops. When `component_intern` or `drop_item_ex` is rejected (such as a full command ring), the break is cancelled and the block stays intact.
- **Persisted retry queue for non-cancellable drops:** Added `PendingDrop` and backward-compatible `XNSV` v1 `SAVE_FLAG_PENDING_DROPS` (`1`, omitted when empty so normal saves stay byte-identical). Failed drops from committed/oversized Controller filter spills, carried-cursor refunds, partial slot rollbacks, and channel overflow are queued, pinned across reloads, and retried on server tick, player leave, and shutdown (with orphaned offline session cursors queued during world save).
- **Transactional GUI slot writes and Survival item consumption:** Replaced unchecked batch inventory flushing with checked, debit-first `set_player_slot` updates for LMB/RMB, shift-click, hotbar swap, drop, double-click gather, Controller filter slots, and carried-cursor refunds. Survival Facade application and Connector Upgrade Kit usage now debit the held item before mutating the block.
- **Opaque `META_ID_INVALID` protection:** Inventory clicks, hotbar swaps, Controller filter slots, `PortBus` item I/O, and item actions now refuse `META_ID_INVALID` (`0xFFFF_FFFF`) stacks instead of attempting to swap over them and losing the carried stack.
- **Authoritative `max_stack` syncing:** Synced live per-slot `max_stack` values from `WorldRead.player_item_details` and `WorldRead.item_details_for` into `ItemCatalog` so unstackable items (such as `diamond_pickaxe`) are never merged past `max_stack` during cursor refunds or clicks.
- **Stale echo-guard and component re-intern fixes:** Tracked `prev_stack` on `PendingSlotWrite` and cleared guards on player leave/join/world load; retried `reintern_all_components` when any `component_intern` call returns `false`; narrowed the committed block-swap guard so real committed removals of matching block IDs are never skipped.

## 2026-12-26 v0.0.1

### Highlights

- Initial unofficial, clean-room Marrow port of `McJtyMods/XNet` `26.3-10.0.4` (`8ba5f863`, MIT) for standalone vanilla Minecraft `26.4.1`, written from scratch in Blood (requires Marrow `v0.3.9+` / post-`v0.3.8` `main` `e7bb5f0f+`, `SDK_SCHEMA_HASH` `0x726AA560EC18A9F7`).
- Full functional parity (`28/28` applicable rows in `PARITY.md`, `1` `n/a` for optional external mods): 25 blocks, 27 items, 4 channel types (8 channels per Controller), 39 recipes, 39 recipe advancements, 25 loot tables, 9 tags, 6 native Minecraft screens, 5 `/xnet` commands, 22 config options, and 2 locales (`en_us`, `ko_kr`).
- Includes standalone MIT `RFToolsBase`-compatible `xnet:machine_frame` (`#c:machine_frames`) and `xnet:filter_module` (`#c:filter_modules`) so every block and Controller filter slot works standalone in Survival, plus `include_c_tags: true` for conventional `#c:*` recipe tags.

### Cables, Connectors, and Facades

#### Improvements

- Added 5 isolated, waterloggable cable colors (Blue, Red, Yellow, Green, and Routing) for Network Cables, Connectors, and Advanced Connectors with chunk-baked multipart models, exact straight/corner/T/cross/end-cap textures, and capped arm ends against non-full-cube facades.
- Added Advanced Connector per-channel facing overrides (accessing a furnace's top, side, and bottom from a single attached face) and the in-place Connector Upgrade Kit preserving `ConsumerId`, name, enabled sides, energy, facade, and channel settings.
- Added Facades with `Gpu.set_block_mimic` (full vanilla AO, lighting, and biome tint such as `grass_block`), `marrow:retextured` item models, `WorldWrite.set_block_imitate` (`IMITATE_SHAPE | IMITATE_COLLISION_SHAPE`) for non-full-cube mimics (slabs, stairs, and fences) restored on reload, peel-only breaking, and 20-block x-ray cable wireframes while holding a cable, connector, or facade.
- Added both `xnet:redstone_proxy` and `xnet:redstone_proxy_upd` (updating, loop-free).

### Channels, Routing, and Interop

#### Improvements

- Added Item, Fluid, Energy, and Logic channels with `@budget(max_heap_allocs: 0)` hot-path helpers, Priority and Round-Robin distribution (including upstream `26.3-10.0.4` skipping of rejecting destinations), 18 ghost filter slots, Blacklist/Tag/Damage/NBT (`MCP1`) matching, 4 numbered Controller Filter Module slots, and atomic rollback.
- Added 16 logic colors (`OFF` + 15 colors), 4-slot AND-mask gating, 4 `RSMode` settings, 4 sensors per connector (`Off`, `Item`, `Fluid`, `Energy`, `Rs`) with unloaded-chunk color retention, and 12 `LogicFilter` output gates with optional pulse duration (`1..9999` ticks) on Advanced Connectors.
- Added Routers (up to 6 local networks, wired routing links, loop-safe, configurable `maxPublishedChannels` error state) and Wireless Routers with Antenna Base + 1 Antenna (Tier 1, 100 blocks), 2 Antennas (Tier 2, 500 blocks), or Antenna Dish (infinite, cross-dimension), with public and owner-private scoping.
- Added cross-mod Marrow `PortBus` interop for `PORT_DOMAIN_ITEM`, `PORT_DOMAIN_FLUID`, and `PORT_DOMAIN_ENERGY` (including live FE mirroring for HUD probes and self-powering without `StateLease` re-entry).
- Added `XNSV` v1 CRC-32 world persistence and canonical unwrapped `MCP1` stateful block drops.

### Native GUIs, Clipboard, and Commands

#### Improvements

- Added 6 integer-snapped, pixel-art Minecraft screens: Controller (search highlight, `Up`/`Down` navigation, double-click 5-second block highlight, confirm-remove modal, two-step `Escape`), Router, Wireless Router, Connector, Filter Module (30 ghost slots, tags, sneak-right-click container copy), and Config (Mod Menu and `/xnet config`, including a one-click `0 FE Mode` preset).
- Added real OS clipboard connector and whole-channel JSON copy/paste up to `2 MiB` via `Ui.get_clipboard` and `Ui.set_clipboard_large` (with `CC`/`C`/`Paste` buttons, `Ctrl+C`/`Ctrl+V`, upstream-compatible greedy matching, `controllerMaxPaste`, paced `32 KiB` chunked C2S/S2C transfer for `> 32 KiB` payloads, and strict fail-closed validation on malformed JSON).
- Added Brigadier `/xnet` commands: `config`, `check`, `rebuild`, `dump`, and standalone `testsetup [x y z]`.

### Known Issues

- Entities dropped vertically onto the top of a `> 1.0`-tall imitated facade (such as a `1.5`-tall fence or wall) pass through the top face on Marrow `e7bb5f0f` because vanilla `BlockStateBase.hasLargeCollisionShape()` is cached from the base block; horizontal collision, narrow side pass-through, and all `<= 1.0`-tall shapes (slabs, stairs) work as expected (tracked in MarrowMC/marrow#827, no `xnet` code change required once fixed in Marrow).
- `xnet:redstone_proxy` currently receives the same 2-hop neighbor update as `xnet:redstone_proxy_upd` when a connector changes strong redstone power.

### Credits

- Original XNet mod and MIT assets by **McJty** and XNet contributors (`LICENSE-UPSTREAM`).
- Standalone Machine Frame recipe and Filter Module texture/recipe from `McJtyMods/RFToolsBase` (`LICENSE-RFTOOLSBASE`).
