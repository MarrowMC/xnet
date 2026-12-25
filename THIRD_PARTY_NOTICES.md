# Third-Party Notices

This repository is an **unofficial Marrow port** of **XNet** written in clean-room Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with McJty, McJtyMods, or Mojang Studios.

## 1. XNet (Upstream)
- **Repository:** https://github.com/McJtyMods/XNet
- **Branch / Version:** `26.3_neo` (`26.3-10.0.4`)
- **Pinned Commit SHA:** `8ba5f863a30b9007c3c88b4a2e91cd2cfae2d846`
- **License:** MIT (verbatim copy in `LICENSE-UPSTREAM`, blob SHA `853b46db127831eb9f8e8a7a8576e41c98619be4`)
- **Authors:** McJty and XNet contributors
- **Imported assets and data:** Block textures (`assets/xnet/textures/block/`), `connector_upgrade.png`, animation `.mcmeta` files, `en_us.json` and `ko_kr.json` translations (extended for standalone block/item keys), recipes, recipe advancements, and item/block tags. `assets/xnet/icon.png` is frame 0 (32x32) cropped from `machine_controller.png`. The three `neoforge:obj` antenna meshes (`antenna.obj`, `antenna_base.obj`, `antenna_dish.obj`) and dynamic `GenericCableBakedModel` were converted into standard vanilla Minecraft JSON block models and multipart blockstates using the upstream MIT textures.
- **Explicit exclusions:**
  - `assets/xnet/textures/gui/*.png` (`controller.png`, `router.png`, `sidegui.png`, `guielements.png`): excluded because they include vanilla-style container sheets and item icons. All in-game GUIs are rendered natively with Marrow's `kit_vanilla` 9-slice bevels, crisp pixel-art badges, and live `Ui.item` icons.
  - `src/api/java/crazypants/`, `src/api/java/mcjty/rftoolscontrol/`, `gradlew`, `gradlew.bat`, `gradle/`, `art/*.blend`: not imported.
  - Unused leftover `terminal` block/item assets, `machine_front_template.png`, `netcable.png`, and Patchouli manual entries under `assets/rftoolsbase/`: not imported.
  - No upstream Java code was copied; all `.blood` code is a clean-room implementation.

## 2. RFToolsBase (Standalone Compatibility Assets)
- **Repository:** https://github.com/McJtyMods/RFToolsBase
- **Branch:** `26.3_neo`
- **Pinned Commit SHA:** `575ae9383c8311caaa3240eecbdc8b26858bf522`
- **License:** MIT (verbatim copy in `LICENSE-RFTOOLSBASE`, blob SHA `404d7dbd7e2c709d9d7a165a3bfac0d022f49b23`)
- **Authors:** McJtyMods (McJty and contributors)
- **Imported assets and data:** `filtermodule.png` (copied as `assets/xnet/textures/item/filter_module.png`), plus the standalone crafting recipe shapes for `machine_frame` (`xnet:machine_frame`, tagged in `#c:machine_frames`) and `filter_module` (`xnet:filter_module`, tagged in `#c:filter_modules`) so every XNet block and the Controller's 4 numbered filter slots work 100% standalone in Survival without requiring a separate RFToolsBase mod.
