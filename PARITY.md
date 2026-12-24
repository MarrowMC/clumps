# Clumps Parity Manifest

- **Upstream:** `https://github.com/jaredlll08/Clumps`
- **Pinned branch / commit:** `26.4.1` (`76f3959925bdaa54768f8d6102b74d93edbba834`, `2026-12-19`, `mod_version=26.4.1`)
- **Upstream license:** MIT (`Copyright (c) 2021 Jaredlll08`, `LICENSE.md` blob SHA-1 `5827ec2a416236a023d6f24bfdb581626c69cd44`)
- **Mod ID / resource namespace:** `clumps` / `clumps`
- **Side:** `.Server` (matches upstream `README.md`: server-side only on 1.17+; vanilla clients receive synced `DATA_VALUE` and `ClientboundTakeItemEntityPacket`)
- **Target Minecraft:** `26.4.1` (standalone Marrow, zero other loaders)
- **Audited Marrow snapshot:** `f2ab81b0` (`marrow 0.3.6`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`, `SDK_OP_COUNT = 257`)
- **Overall status:** `BLOCKED_ON_CORE` (`v0.0.1` withheld until every `blocked:*` row reaches `done` and passes live headless E2E + dual-resolution screenshots + silent audio check + video keyframe inspection)

## 16-Surface Upstream Count Summary

| # | Surface | Upstream Count | Ported / Done | Blocked on Core | Notes |
|---|---|---:|---:|---:|---|
| 1 | Blocks | 0 | 0 | 0 | None upstream. |
| 2 | Items | 0 | 0 | 0 | None upstream (`item_icon=minecraft:experience_bottle` is metadata only). |
| 3 | Creative tabs | 0 | 0 | 0 | None upstream. |
| 4 | Recipes | 0 | 0 | 0 | None upstream. |
| 5 | Data and worldgen | 0 | 0 | 0 | Zero tags, loot tables, advancements, enchantments, or worldgen. |
| 6 | Entities, effects, fluids, particles | 0 registered (1 vanilla modified) | Engine done | 1 (`ExperienceOrb` hooks) | Modifies vanilla `net.minecraft.world.entity.ExperienceOrb` only. |
| 7 | GUIs, HUDs, and tooltips | 0 | 0 | 0 | None upstream. |
| 8 | Keybinds | 0 | 0 | 0 | None upstream. |
| 9 | Commands | 0 | 0 | 0 | None upstream. |
| 10 | Config | 0 | 0 | 0 | None upstream. |
| 11 | Networking | 0 custom | 0 | 0 | Relies on vanilla `SynchedEntityData` (`DATA_VALUE`) and `ClientboundTakeItemEntityPacket`. |
| 12 | Visuals and rendering | 0 in-game (1 `icon.png` excluded) | 1 (excluded) | 1 (`DATA_VALUE` sync) | `icon.png` excluded as Mojang-derived (see `THIRD_PARTY_NOTICES.md`). Orb size uses vanilla `ExperienceOrb.getIcon()` (`0..=10`). |
| 13 | Audio | 0 custom (1 vanilla event) | 0 custom | 1 (`player.take`) | Vanilla `SoundEvents.EXPERIENCE_ORB_PICKUP` triggered by `ServerPlayer.take(orb, 1)`. |
| 14 | Localization | 0 | 0 | 0 | Zero `en_us.json` or translation files upstream. |
| 15 | Cross-mod interop / Public API | 6 API types/constants | 6 (Blood API) | 0 (live hook wiring below) | `ClumpsConstants`, `IValueEvent`, `IRepairEvent`, `IEventHandler`/`ClumpsEvents`, `ClumpsCommon.pickupXPEvent`, `IPlatformHelper.getRepairRatio`. |
| 16 | Security & conservation | 8 invariants | 8 (engine + tests) | 4 (live execution) | Exact 128-bit XP conservation, overflow guards, `i2s` reload recovery, dead/spectator/dim/concurrent guards, fail-closed codecs, atomic rollback. |

## Detailed Parity Rows

### A. XP Orb Clumping & Merging (`MixinExperienceOrb`)

| ID | Upstream Behavior | Blood Implementation | Live `26.4.1` Status |
|---|---|---|---|
| `P-CLM-01` | `canMerge(ExperienceOrb)`: returns `other.isAlive() && this != other` (bypasses `id % 40` and `value` equality) | `can_merge_orbs` (`engine.blood`), also checks `self.alive` and same `dim` | `blocked:GAP-CLM-01` |
| `P-CLM-02` | `canMerge(ExperienceOrb, int, int)`: returns `orb.isAlive()` (bypasses `id % 40` and `value` equality) | `can_merge_spawn` (`engine.blood`), also checks same `dim` | `blocked:GAP-CLM-01` |
| `P-CLM-03` | Multi-value `clumps$clumpedMap` (`value -> count`) supporting different XP values in one orb | `OrbMap` (`orb_map.blood`): 16 inline sorted buckets (0 alloc) + bounded spill up to 4,096 | `done` (data structure) |
| `P-CLM-04` | `merge(ExperienceOrb)`: combines maps, sets `age = min(this.age, other.age)`, updates `count`, resolves `value`, calls `other.discard()` | `handle_merge` (`engine.blood`), atomic rollback on backend failure | `blocked:GAP-CLM-01,GAP-CLM-02,GAP-CLM-04` |
| `P-CLM-05` | `scanForMerges()` cadence (`tickCount % 20 == 1`) and box (`getBoundingBox().inflate(0.5)`) | `should_scan_merges`, `orb_scan_box`, `handle_scan_for_merges` | `blocked:GAP-CLM-01,GAP-CLM-02` |
| `P-CLM-06` | `tryMergeToExisting(ServerLevel, Vec3, int)`: queries `AABB.ofSize(pos, 1.0, 1.0, 1.0)`, folds `(value, 1)` into first alive orb, updates `count`, resets `age = 0` | `handle_try_merge_spawn`, `handle_try_merge_into` (`engine.blood`) | `blocked:GAP-CLM-01,GAP-CLM-02,GAP-CLM-04` |
| `P-CLM-07` | `ExperienceOrb.award` / `awardWithDirection` splits via `getExperienceValue` (11 tiers: `1..2477`) and merges into existing orb | `experience_split_value` (`math.blood`), `handle_award` (`engine.blood`, `O(1)` batching for repeated tiers) | `blocked:GAP-CLM-01,GAP-CLM-02,GAP-CLM-04` |
| `P-CLM-08` | `clumps$resolve()`: writes total XP to `DATA_VALUE` via `setValue(int)` so vanilla `getIcon()` (`0..=10`) scales the rendered orb | `orb_map_resolve` (`orb_map.blood`), `orb_icon_for_value` (`math.blood`) | `blocked:GAP-CLM-02` |

### B. Pickup, Mending, Score, and Audio (`playerTouch` & `repairPlayerItems`)

| ID | Upstream Behavior | Blood Implementation | Live `26.4.1` Status |
|---|---|---|---|
| `P-PKP-01` | Server-only `playerTouch` (`player instanceof ServerPlayer`), cancels vanilla `playerTouch` | `handle_player_touch` (`engine.blood`) | `blocked:GAP-CLM-01` |
| `P-PKP-02` | Bypass vanilla `takeXpDelay == 0` gate and set `serverPlayer.takeXpDelay = 0` | `CLUMPS_TAKE_XP_DELAY = 0`, `OrbBackend.set_player_xp_delay` | `blocked:GAP-CLM-01,GAP-CLM-03` |
| `P-PKP-03` | Call `serverPlayer.take(this, 1)` before `discard()` (triggers `ClientboundTakeItemEntityPacket` pickup animation + `EXPERIENCE_ORB_PICKUP` sound) | `OrbBackend.player_take_orb` strictly before `despawn_orb` | `blocked:GAP-CLM-01,GAP-CLM-03` |
| `P-PKP-04` | Run `REPAIR_WITH_XP` (Mending) across every `(value, count)` entry (`getRandomItemWith` + `modifyDurabilityToRepairFromXp` + recursive/iterative leftover repair) | `repair_slots_once`, `repair_slots_batch` (`mending.blood`), `build_pickup_plan` (`engine.blood`) | `blocked:GAP-CLM-03` |
| `P-PKP-05` | Sum leftover XP across all buckets and call `serverPlayer.giveExperiencePoints(toGive)` (which also calls `Player.increaseScore(toGive)` and sets `lastSentExp = -1`) | `handle_player_touch` + `OrbBackend.award_xp_points` | `blocked:GAP-CLM-03` (overlaps `GAP-RCH-06`, `FW-GAP-01`) |
| `P-PKP-06` | Discard orb after collection (`this.discard()`), including 0-value orbs | `OrbBackend.despawn_orb` (`WorldWrite.entity_despawn` exists; needs sync drain) | `blocked:GAP-CLM-01,GAP-CLM-03` |

### C. Persistence & Save/Reload (`addAdditionalSaveData` & `readAdditionalSaveData`)

| ID | Upstream Behavior | Blood Implementation | Live `26.4.1` Status |
|---|---|---|---|
| `P-SAV-01` | Persist per-orb `(value -> count)` map across chunk unload/reload, world save/reload, and dimension travel | `CLMP` v1 binary codec with CRC-32C (`codec.blood`, `<= 204 B` inline, `<= 49,164 B` max) | `blocked:GAP-CLM-04` |
| `P-SAV-02` | Restore `DATA_VALUE` and `count` on entity load (recovers from vanilla `ExperienceOrb.addAdditionalSaveData` `i2s` signed-16-bit truncation of `Value > 32767`) | `handle_track_start` (`engine.blood`), also protects un-merged `value > 32767` orbs | `blocked:GAP-CLM-01,GAP-CLM-02,GAP-CLM-04` |
| `P-SAV-03` | Fallback to `{getValue(): count}` when no stored map exists on an entity | `orb_map_from_vanilla` + `load_orb_map_from_backend` | `blocked:GAP-CLM-01,GAP-CLM-04` |
| `P-SAV-04` | Evict in-memory cache on entity removal (`KILLED`, `DISCARDED`, `UNLOADED_*`, `CHANGED_DIMENSION`) and flush dirty entries on unload | `handle_track_end`, `flush_dirty_orbs` (`engine.blood`) | `blocked:GAP-CLM-01,GAP-CLM-04` |
| `P-SAV-05` | `ClumpsConstants.CLUMPED_MAP_CODEC` string-keyed integer map (`ClumpsStoredValues` / legacy `clumpedMap`) | `encode_orb_map_json`, `decode_orb_map_json` (`codec.blood`), constants in `api.blood` | `done` (standalone codec; optional legacy-world NBT import noted in `GAP-CLM-04`) |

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

| ID | Invariant / Upstream Bug Fixed | Engine & Test Status | Live `26.4.1` Status |
|---|---|---|---|
| `P-SEC-01` | Exact conservation: `awarded + mending_consumed + repair_event_consumed + despawned + remaining == spawned + value_added - value_removed` | `done` (10,000-step randomized test + 1,200-orb test) | `blocked:GAP-CLM-01..04` |
| `P-SEC-02` | Fix upstream `clumps$resolve()` `i32` overflow (`key * val` and `Integer::sum`) and `.orElse(1)` on empty map | `done` (128-bit `XpTotal`, saturating `DATA_VALUE`, empty -> `0`) | `blocked:GAP-CLM-02` |
| `P-SEC-03` | Fix upstream stale `count` in `merge` and `tryMergeToExisting` (computed before adding the merged map) | `done` (computed strictly post-merge) | `blocked:GAP-CLM-02` |
| `P-SEC-04` | Fix upstream `clumps$getClumpedMap()` hardcoding `count = 1` instead of vanilla `this.count` | `done` (`orb_map_from_vanilla(value, count)`) | `blocked:GAP-CLM-02` |
| `P-SEC-05` | Fix `toRepair * amount` `i32` overflow and `Player.giveExperiencePoints` `iadd` wrap-to-zero at `i32::MAX` | `done` (`u64` math + `<= I32_MAX` chunking + retain unaccepted XP) | `blocked:GAP-CLM-03` |
| `P-SEC-06` | Guard against dead, `NaN`-health, spectator, wrong-dimension, and concurrent same-tick players | `done` (`can_player_pickup` + `orb.alive` check) | `blocked:GAP-CLM-01` |
| `P-SEC-07` | Prevent server-thread hangs on huge `count` (`O(1)` Mending fast-forward + `MAX_REPAIR_EVENT_ITERS_PER_TOUCH` deferral preserving pre-`ValueEvent` value) | `done` (tested at `count = I32_MAX`, `U64_MAX`, and `70,000`) | `blocked:GAP-CLM-03` |
| `P-SEC-08` | Fail-closed `CLMP` v1 and JSON decoding (CRC-32C, bounds, canonical sort, no dupes, no overflow) and atomic rollback on backend write failure | `done` (every `CodecError` + 200 fuzz blobs + rollback tests) | `done` |

## Open Marrow Core Gaps

| Gap ID | Severity | Summary |
|---|---|---|
| `GAP-CLM-01` | Critical | Single server-domain `HOOK_XP_ORB` (cancellable, zero-tax when unsubscribed, sync command drain) for `tryMergeToExisting`, `canMerge`/`merge`, `playerTouch`, and `onTrackingStart`/`onTrackingEnd` |
| `GAP-CLM-02` | Critical | Reflection-free `ExperienceOrb` `value` (`DATA_VALUE`), `count`, `age`, `health` read and write |
| `GAP-CLM-03` | Critical | Ring-native Mending batch (`player_absorb_xp_batch`), `player_take_entity`, `player_set_xp_delay`, and overflow-safe live `WorldWrite.player_add_xp` (overlaps `GAP-RCH-06` and `FW-GAP-01`) |
| `GAP-CLM-04` | Critical | Mod-scoped per-entity persistent data backed by vanilla `26.4.1` `Entity` `DataComponents.CUSTOM_DATA` (`"data"`) |
