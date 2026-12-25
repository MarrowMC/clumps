# Changelog

All notable changes to this unofficial Marrow port of Clumps are recorded here.

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Metadata and Icon**: Clumps now shows an original 64x64 pixel-art XP-orb cluster icon, description, author credits, and upstream, Modrinth, and CurseForge links inside Mod Menu, with no dead Configure button since Clumps has no config options. ([#2](https://github.com/MarrowMC/clumps/pull/2))

### Mod Menu & Metadata

#### Improvements

- Added `MCAT` manifest metadata in `marrow.blood` (`description`, `icon`, `repo`, `homepage`, `issues`, `authors`, `contributors`, `links`, `namespaces`, and `has_config_screen: false`) and bumped `sdk` to `^0.3.8`. ([#2](https://github.com/MarrowMC/clumps/pull/2))
- Added an original, clean-room 64x64 RGBA pixel-art icon at `assets/clumps/icon.png` (MIT, replacing the excluded upstream icon and documented in `THIRD_PARTY_NOTICES.md`) while keeping minimal server-only capabilities (`[.WorldRead, .WorldWrite]`). ([#2](https://github.com/MarrowMC/clumps/pull/2))

**Full Changelog**: https://github.com/MarrowMC/clumps/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Multi-Value XP Orb Clumping**: Nearby XP orbs of different values now merge into one entity both when spawned (such as Bottles o' Enchanting) and during vanilla's 20-tick merge scan, cutting entity clutter around farms with no client mod required. ([#1](https://github.com/MarrowMC/clumps/pull/1))
- **Instant Pickup and Full Mending Parity**: Walking into a clump collects every merged orb immediately with `takeXpDelay` reset to `0`, plays the vanilla pickup sound and animation, repairs all damaged `minecraft:repair_with_xp` (Mending) gear across the stored value map, and grants the exact leftover XP and score in one step. ([#1](https://github.com/MarrowMC/clumps/pull/1))
- **Lossless Save and Reload Above 32,767 XP**: Clumped orbs store a CRC-32C-checked `CLMP` v1 map on the entity itself (`marrow:mods.clumps`), so clumps larger than `32,767` XP survive chunk unloads, world reloads, and dimension travel with their full XP and full-size orb icon intact. ([#1](https://github.com/MarrowMC/clumps/pull/1))
- **Public Blood Event API**: Other Blood mods can use `ClumpsEvents` (`PickupXpEvent`, `ValueEvent`, `RepairEvent`) and `DefaultClumpsEvents` to veto pickups, adjust per-bucket XP values, or repair custom items before vanilla Mending runs. ([`414fa31`](https://github.com/MarrowMC/clumps/commit/414fa31fec6ef8de032030d4d9871eea98419c1a))

### Clumping & Gameplay

#### Improvements

- Added the clean-room, server-only (`side: .Server`) Clumps engine with 128-bit unsigned `XpTotal` accounting, a sorted `OrbMap` holding 16 inline buckets with zero heap allocations (spilling up to `4,096` distinct values), and an iterative `REPAIR_WITH_XP` solver with `O(1)` fast-forward. ([`414fa31`](https://github.com/MarrowMC/clumps/commit/414fa31fec6ef8de032030d4d9871eea98419c1a))
- Wired live `on_xp_orb` (`.XpOrb`, `HOOK_XP_ORB`) and `LiveOrbBackend` across all five lifecycle events (`TRY_MERGE_SPAWN`, `MERGE`, `PICKUP`, `TRACK_START`, `TRACK_END`) using `WorldRead.xp_orb_event`, `xp_orb_get`, `entity_data_get`, and `WorldWrite.xp_orb_set`, `entity_data_set`, `player_set_xp_delay`, `player_take_entity`, `player_absorb_xp_batch`, and `entity_despawn` (requires Marrow `v0.3.7+` / `3e837b92`+, `SDK_SCHEMA_HASH = 0x2995F92DEA182809`). ([#1](https://github.com/MarrowMC/clumps/pull/1))
- Preserved vanilla `ExperienceOrb.getIcon()` sizing (`0..=10`) on unmodified clients by syncing `DATA_VALUE` on merge, spawn-merge, and `TRACK_START` (before the client spawn packet), while keeping custom orb `Age` untouched during `TRACK_START` restores. ([#1](https://github.com/MarrowMC/clumps/pull/1))
- Added dirty-entry flushing in `on_world_save` and on `TRACK_END` for all non-destructive removal reasons (including shutdown `ENTITY_REMOVAL_UNKNOWN`). ([#1](https://github.com/MarrowMC/clumps/pull/1))

#### Bug fixes

- Prevented `i32` overflow and negative-value icon shrinkage when resolving large clumps by saturating synced `DATA_VALUE` at `2,147,483,647` while keeping exact 128-bit totals, and resolved empty maps to `0` instead of `1`. ([`414fa31`](https://github.com/MarrowMC/clumps/commit/414fa31fec6ef8de032030d4d9871eea98419c1a))
- Computed `ExperienceOrb.count` strictly after merging in both `merge` and `tryMergeToExisting`, and preserved vanilla `Count > 1` on un-clumped orbs. ([`414fa31`](https://github.com/MarrowMC/clumps/commit/414fa31fec6ef8de032030d4d9871eea98419c1a))
- Guarded against dead, spectator, and same-tick unmirrored orb pickups, always cancelled vanilla `ExperienceOrb.merge` when a merge is deferred or rejected so clumped value maps are never dropped, and added zero-on-failed-despawn protection against duplicate XP. ([#1](https://github.com/MarrowMC/clumps/pull/1))

### Persistence & API

#### Improvements

- Added the canonical, fail-closed `CLMP` v1 binary codec (Castagnoli CRC-32C, `<= 204 B` inline, `<= 49,164 B` max) and a strict JSON codec matching upstream `ClumpsConstants.CLUMPED_MAP_CODEC`, plus `CLUMPS_STORED_VALUES_KEY`, `LEGACY_CLUMPS_STORED_VALUES_KEY`, `DEFAULT_REPAIR_RATIO`, and the `ClumpsEvents` service. ([`414fa31`](https://github.com/MarrowMC/clumps/commit/414fa31fec6ef8de032030d4d9871eea98419c1a))
- Persisted un-merged orbs with `value > 32,767` on `TRACK_START` so vanilla's signed 16-bit `Value` NBT field cannot truncate them on save. ([#1](https://github.com/MarrowMC/clumps/pull/1))

**Note:** Unofficial Marrow port of [jaredlll08/Clumps](https://github.com/jaredlll08/Clumps) `26.4.1` (`MIT`), not made by, endorsed by, or affiliated with Jaredlll08 or BlameJared. Original mod by Jaredlll08 (see `THIRD_PARTY_NOTICES.md`).

**Full Changelog**: https://github.com/MarrowMC/clumps/commits/v0.0.1
