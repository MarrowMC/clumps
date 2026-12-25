# Clumps Parity Manifest

- **Upstream:** `https://github.com/jaredlll08/Clumps`
- **Pinned branch / commit:** `26.4.1` (`76f3959925bdaa54768f8d6102b74d93edbba834`, `2026-12-19`, `mod_version=26.4.1`)
- **Upstream license:** MIT (`Copyright (c) 2021 Jaredlll08`, `LICENSE.md` blob SHA-1 `5827ec2a416236a023d6f24bfdb581626c69cd44`)
- **Mod ID / resource namespace:** `clumps` / `clumps`
- **Side:** `.Server` (matches upstream `README.md`: server-side only on 1.17+; vanilla clients receive synced `DATA_VALUE` and `ClientboundTakeItemEntityPacket`)
- **Target Minecraft:** `26.4.1` (standalone Marrow, zero other loaders)
- **Verified Marrow snapshot:** `0e937e82` (`marrow 0.3.6` + `MarrowMC/marrow#501` `3e837b92`, `SDK_SCHEMA_HASH = 0x2995F92DEA182809`, `ABI_SCHEMA_HASH = 0xFCFF118FD76C8DA1`, `355` opcodes, `49` hooks; requires Marrow `v0.3.7+`)
- **Overall status:** `100%` (`33/33` detailed rows `done`, `0` remaining, `0` blocked, `0` stubs)

## 16-Surface Upstream Count Summary

| # | Surface | Upstream Count | Ported / Done | Blocked on Core | Notes |
|---|---|---:|---:|---:|---|
| 1 | Blocks | 0 | 0 | 0 | None upstream. |
| 2 | Items | 0 | 0 | 0 | None upstream (`item_icon=minecraft:experience_bottle` is metadata only). |
| 3 | Creative tabs | 0 | 0 | 0 | None upstream. |
| 4 | Recipes | 0 | 0 | 0 | None upstream. |
| 5 | Data and worldgen | 0 | 0 | 0 | Zero tags, loot tables, advancements, enchantments, or worldgen. |
| 6 | Entities, effects, fluids, particles | 0 registered (1 vanilla modified) | 1 | 0 | Hooks vanilla `net.minecraft.world.entity.ExperienceOrb` via `.XpOrb` (`HOOK_XP_ORB`, bit 48). |
| 7 | GUIs, HUDs, and tooltips | 0 | 0 | 0 | None upstream. |
| 8 | Keybinds | 0 | 0 | 0 | None upstream. |
| 9 | Commands | 0 | 0 | 0 | None upstream. |
| 10 | Config | 0 | 0 | 0 | None upstream. |
| 11 | Networking | 0 custom | 0 | 0 | Relies on vanilla `SynchedEntityData` (`DATA_VALUE`) and `ClientboundTakeItemEntityPacket`. |
| 12 | Visuals and rendering | 0 in-game (1 `icon.png` excluded) | 1 | 0 | Upstream `icon.png` excluded as Mojang-derived; replaced with original clean-room 64x64 RGBA `assets/clumps/icon.png` for Mod Menu (see `THIRD_PARTY_NOTICES.md`). Orb size uses vanilla `ExperienceOrb.getIcon()` (`0..=10`) synced via `WorldWrite.xp_orb_set`. |
| 13 | Audio | 0 custom (1 vanilla event) | 1 | 0 | Vanilla `SoundEvents.EXPERIENCE_ORB_PICKUP` triggered by `WorldWrite.player_take_entity(pid, orb, 1)` before `entity_despawn`. |
| 14 | Localization | 0 | 0 | 0 | Zero `en_us.json` or translation files upstream. |
| 15 | Cross-mod interop / Public API | 6 API types/constants | 6 | 0 | `ClumpsConstants`, `IValueEvent`, `IRepairEvent`, `IEventHandler`/`ClumpsEvents`, `ClumpsCommon.pickupXPEvent`, `IPlatformHelper.getRepairRatio`. |
| 16 | Security & conservation | 8 invariants | 8 | 0 | Exact 128-bit XP conservation, overflow guards, `i2s` reload recovery, dead/spectator/dim/concurrent/same-tick guards, fail-closed codecs, atomic rollback. |

## Detailed Parity Rows (33/33 `done`)

### A. XP Orb Clumping & Merging (`MixinExperienceOrb`)

| ID | Upstream Behavior | Blood Implementation | Live `26.4.1` Status |
|---|---|---|---|
| `P-CLM-01` | `canMerge(ExperienceOrb)`: returns `other.isAlive() && this != other` (bypasses `id % 40` and `value` equality) | `can_merge_orbs` (`engine.blood`) + `HOOK_XP_ORB` (`XP_ORB_EV_MERGE`, `live.blood`) | `done` |
| `P-CLM-02` | `canMerge(ExperienceOrb, int, int)`: returns `orb.isAlive()` (bypasses `id % 40` and `value` equality) | `can_merge_spawn` (`engine.blood`) + `XP_ORB_EV_TRY_MERGE_SPAWN` (`live.blood`) | `done` |
| `P-CLM-03` | Multi-value `clumps$clumpedMap` (`value -> count`) supporting different XP values in one orb | `OrbMap` (`orb_map.blood`): 16 inline sorted buckets (0 alloc) + bounded spill up to 4,096 | `done` |
| `P-CLM-04` | `merge(ExperienceOrb)`: combines maps, sets `age = min(this.age, other.age)`, updates `count`, resolves `value`, calls `other.discard()` | `handle_merge` (`engine.blood`) + `LiveOrbBackend` (`live.blood`), always cancels vanilla `merge` | `done` |
| `P-CLM-05` | `scanForMerges()` cadence (`tickCount % 20 == 1`) and box (`getBoundingBox().inflate(0.5)`) | `should_scan_merges`, `orb_scan_box`, `handle_scan_for_merges`, verified live with 210 mixed orbs -> 1 | `done` |
| `P-CLM-06` | `tryMergeToExisting(ServerLevel, Vec3, int)`: queries `AABB.ofSize(pos, 1.0, 1.0, 1.0)`, folds `(value, 1)` into first alive orb, updates `count`, resets `age = 0` | `handle_try_merge_spawn`, `handle_try_merge_into` + `XP_ORB_EV_TRY_MERGE_SPAWN` | `done` |
| `P-CLM-07` | `ExperienceOrb.award` / `awardWithDirection` splits via `getExperienceValue` (11 tiers: `1..2477`) and merges into existing orb | `experience_split_value`, `handle_award`, verified live with 6 and 8 thrown Bottles o' Enchanting -> 1 orb | `done` |
| `P-CLM-08` | `clumps$resolve()`: writes total XP to `DATA_VALUE` via `setValue(int)` so vanilla `getIcon()` (`0..=10`) scales the rendered orb | `orb_map_resolve`, `orb_icon_for_value`, `WorldWrite.xp_orb_set` (verified `Value: 1` vs `8,610` and `50,073`) | `done` |

### B. Pickup, Mending, Score, and Audio (`playerTouch` & `repairPlayerItems`)

| ID | Upstream Behavior | Blood Implementation | Live `26.4.1` Status |
|---|---|---|---|
| `P-PKP-01` | Server-only `playerTouch` (`player instanceof ServerPlayer`), cancels vanilla `playerTouch` | `dispatch_live_pickup` (`live.blood`) + `handle_player_touch` (`engine.blood`) | `done` |
| `P-PKP-02` | Bypass vanilla `takeXpDelay == 0` gate and set `serverPlayer.takeXpDelay = 0` | `WorldWrite.player_set_xp_delay(pid, 0)` | `done` |
| `P-PKP-03` | Call `serverPlayer.take(this, 1)` before `discard()` (triggers `ClientboundTakeItemEntityPacket` pickup animation + `EXPERIENCE_ORB_PICKUP` sound) | `WorldWrite.player_take_entity(pid, orb, 1)` queued strictly before `entity_despawn`; verified via silent `ALSOFT_DRIVERS=wave` WAV | `done` |
| `P-PKP-04` | Run `REPAIR_WITH_XP` (Mending) across every `(value, count)` entry (`getRandomItemWith` + `modifyDurabilityToRepairFromXp` + iterative leftover repair) | `WorldWrite.player_absorb_xp_batch` + `build_pickup_plan` + `mending.blood`; verified live (multi-slot, partial, odd damage) | `done` |
| `P-PKP-05` | Sum leftover XP across all buckets and call `serverPlayer.giveExperiencePoints(toGive)` (also updates `Player.increaseScore` and `lastSentExp = -1`) | `WorldWrite.player_absorb_xp_batch` (`giveExperiencePointsSafe`); matches upstream/vanilla `giveExperiencePoints` | `done` |
| `P-PKP-06` | Discard orb after collection (`this.discard()`), including 0-value orbs | `WorldWrite.entity_despawn` in FIFO order after `player_absorb_xp_batch` (with sync drain) | `done` |

### C. Persistence & Save/Reload (`addAdditionalSaveData` & `readAdditionalSaveData`)

| ID | Upstream Behavior | Blood Implementation | Live `26.4.1` Status |
|---|---|---|---|
| `P-SAV-01` | Persist per-orb `(value -> count)` map across chunk unload/reload, world save/reload, and dimension travel | `CLMP` v1 binary codec with CRC-32C (`codec.blood`) in `DataComponents.CUSTOM_DATA` (`marrow:mods.clumps`) via `entity_data_set`/`get` | `done` |
| `P-SAV-02` | Restore `DATA_VALUE` and `count` on entity load (recovers from vanilla `ExperienceOrb.addAdditionalSaveData` `i2s` signed-16-bit truncation of `Value > 32767`) | `handle_track_start` on `XP_ORB_EV_TRACK_START` (before client spawn packet); verified live with `50,073` XP save/quit/relaunch | `done` |
| `P-SAV-03` | Fallback to `{getValue(): count}` when no stored map exists on an entity | `orb_map_from_vanilla` + `load_live_primary_map` (skips upcall when `XP_ORB_FLAG_HAS_ENTITY_DATA == 0`) | `done` |
| `P-SAV-04` | Evict in-memory cache on entity removal (`KILLED`, `DISCARDED`, `UNLOADED_*`, `CHANGED_DIMENSION`, `UNKNOWN`) and flush dirty entries on unload/save | `handle_track_end` on `XP_ORB_EV_TRACK_END` + `flush_dirty_orbs` in `on_world_save` | `done` |
| `P-SAV-05` | `ClumpsConstants.CLUMPED_MAP_CODEC` string-keyed integer map (`ClumpsStoredValues` / legacy `clumpedMap`) | `encode_orb_map_json`, `decode_orb_map_json` (`codec.blood`), constants in `api.blood` (standalone Marrow saves use `marrow:mods.clumps`) | `done` |

### D. Public API (`com.blamejared.clumps.api.*`)

| ID | Upstream Symbol | Blood Equivalent (`api.blood` / `mending.blood`) | Status |
|---|---|---|---|
| `P-API-01` | `ClumpsConstants.CLUMPS_STORED_VALUES_KEY` (`"ClumpsStoredValues"`) | `pub const CLUMPS_STORED_VALUES_KEY` | `done` |
| `P-API-02` | `ClumpsConstants.LEGACY_CLUMPS_STORED_VALUES_KEY` (`"clumpedMap"`) | `pub const LEGACY_CLUMPS_STORED_VALUES_KEY` | `done` |
| `P-API-03` | `ClumpsCommon.pickupXPEvent` (cancellable pickup predicate) | `PickupXpEvent` + `ClumpsEvents.on_pickup_xp` | `done` |
| `P-API-04` | `IValueEvent` / `ValueEvent` (fired once per distinct value bucket) | `ValueEvent` + `ClumpsEvents.on_value` | `done` |
| `P-API-05` | `IRepairEvent` / `RepairEvent` (fired before vanilla Mending; skips vanilla if modified) | `RepairEvent` + `ClumpsEvents.has_repair_listener` / `on_repair` | `done` |
| `P-API-06` | `IPlatformHelper.getRepairRatio` (default `1.0f`) | `DEFAULT_REPAIR_RATIO` + `MendingSlot.repair_ratio` | `done` |

### E. Security, Conservation & Upstream Bug Fixes

| ID | Invariant / Upstream Bug Fixed | Verification | Live `26.4.1` Status |
|---|---|---|---|
| `P-SEC-01` | Exact conservation: `awarded + mending_consumed + repair_event_consumed + despawned + remaining == spawned + value_added - value_removed` | 10,000-step randomized test + 1,200-orb test + live `8,610`, `1,435`, `100`, `10`, `54`, `1,395`, `550`, `50,073`, `8,110` XP checks | `done` |
| `P-SEC-02` | Fix upstream `clumps$resolve()` `i32` overflow (`key * val` and `Integer::sum`) and `.orElse(1)` on empty map | 128-bit `XpTotal`, saturating `DATA_VALUE`, empty -> `0` (`SimHost` + unit tests) | `done` |
| `P-SEC-03` | Fix upstream stale `count` in `merge` and `tryMergeToExisting` (computed before adding the merged map) | Computed strictly post-merge (verified live: `Count = 210` and `Count = 25`) | `done` |
| `P-SEC-04` | Fix upstream `clumps$getClumpedMap()` hardcoding `count = 1` instead of vanilla `this.count` | `orb_map_from_vanilla(value, count)` (verified live in `C2` and `D3` with `Count: 2`) | `done` |
| `P-SEC-05` | Fix `toRepair * amount` `i32` overflow and `Player.giveExperiencePoints` `iadd` wrap-to-zero at `i32::MAX` | `u64`/`long` math + `giveExperiencePointsSafe` saturation (`SimHost` + unit tests) | `done` |
| `P-SEC-06` | Guard against dead, `NaN`-health, spectator, wrong-dimension, same-tick unmirrored, and concurrent players | `ev.flags` (`PLAYER_ALIVE`, `PLAYER_SPECTATOR`) + `entity_get` mirror guard + zero-on-failed-despawn; verified live (`B1`, `D1`, `D2`, `D5`) | `done` |
| `P-SEC-07` | Prevent server-thread hangs on huge `count` (`O(1)` Mending fast-forward + `MAX_REPAIR_EVENT_ITERS_PER_TOUCH` deferral preserving pre-`ValueEvent` value) | Tested at `count = I32_MAX`, `U64_MAX`, and `70,000` | `done` |
| `P-SEC-08` | Fail-closed `CLMP` v1 and JSON decoding (CRC-32C, bounds, canonical sort, no dupes, no overflow) and atomic rollback on backend write failure | Every `CodecError` + 200 fuzz blobs + rollback tests + `SimHost` | `done` |

## Notes on Vanilla `26.4.1` Behavior

- **Exact-level `f32` rounding in `Player.giveExperiencePoints`:** Both upstream Clumps (`MixinExperienceOrb.java:115`) and vanilla `ExperienceOrb.playerTouch` call `Player.giveExperiencePoints(int)`. On `26.4.1`, awarding `1,395` XP from level `0` lands on exact `XpTotal = 1395, XpLevel = 30, XpP = 0.0`, while awarding `550` XP lands on exact `XpTotal = 550, Score += 550` and vanilla `XpLevel = 19, XpP = 0.999999` due to vanilla's `f32` progress loop.
- **Resolved core gaps:** `GAP-CLM-01` through `GAP-CLM-04` were resolved in `MarrowMC/marrow#501` (`3e837b92`).
