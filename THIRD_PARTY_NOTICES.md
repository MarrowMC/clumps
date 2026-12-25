# Third-Party Notices

This repository is an **unofficial Marrow port** of **Clumps** (`clumps`). It is not made by, endorsed by, or affiliated with Jaredlll08 or BlameJared.

## Upstream Project

- **Name:** Clumps (`clumps`)
- **Author:** Jaredlll08 (`com.blamejared.clumps`)
- **Repository:** https://github.com/jaredlll08/Clumps
- **Pinned branch / version:** `26.4.1` (`mod_version=26.4.1`)
- **Pinned commit SHA:** `76f3959925bdaa54768f8d6102b74d93edbba834` (`2026-12-19`, `Port to 26.4.1`)
- **License:** MIT (`Copyright (c) 2021 Jaredlll08`)
- **License blob SHA-1:** `5827ec2a416236a023d6f24bfdb581626c69cd44`
- **Verbatim license copy:** [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)

## Included Upstream Files

- `LICENSE-UPSTREAM` (verbatim copy of upstream `LICENSE.md`, MIT).
- No other upstream files are copied. Upstream contains zero `assets/` or `data/` files, zero localization (`lang/*.json`) files, zero tags, zero recipes, zero sounds, and zero fonts.

## License Audit & Exclusions

- A full recursive scan of all 50 tracked files at commit `76f3959925bdaa54768f8d6102b74d93edbba834` found only the root `LICENSE.md` (MIT, `Copyright (c) 2021 Jaredlll08`), matching `fabric/src/main/resources/fabric.mod.json` (`"license": "MIT"`) and `neoforge/src/main/resources/META-INF/neoforge.mods.toml` (`license = "MIT"`).
- Zero nested license, notice, or credit files exist in upstream.
- **Excluded `common/src/main/resources/icon.png`** (206 bytes, `128x128` `pal8`, blob SHA-1 `8cd6d04ad1fd48340da2c74602c4a38e380c52a6`): visual inspection shows an upscaled green-tinted concentric 16x16 pixel orb closely matching Mojang's vanilla `experience_orb.png` sprite. Excluded to ensure zero Mojang-derived artwork is bundled. `assets/clumps/icon.png` in this repository is original, clean-room 64x64 RGBA pixel art (a cluster of merging XP orbs on a beveled dark slate tile) authored by MarrowMC contributors under MIT.
- **Excluded build and loader files:** `gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.jar`, `build-logic/`, `*.gradle`, `Jenkinsfile`, `pack.mcmeta`, `clumps.mixins.json`, and all Fabric/NeoForge/Mixin Java sources (never executed).
- All `.blood` source files in this repository are clean-room implementations written for standalone Marrow.
