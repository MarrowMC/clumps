# Clumps (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Clumps](https://github.com/jaredlll08/Clumps) (`26.4.1`, commit `76f39599`, MIT) by Jaredlll08, written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Jaredlll08 or BlameJared.

> **Status: Blocked on Marrow core (`v0.0.1` not yet released).** The complete multi-value `OrbMap`, exact 128-bit `XpTotal` arithmetic, `CLMP` v1 binary codec (CRC-32C) and upstream JSON map codec, iterative overflow-safe Mending (`REPAIR_WITH_XP`) solver, public `ClumpsEvents` Blood API (`PickupXpEvent`, `ValueEvent`, `RepairEvent`), deterministic `engine.blood`, and `StateLease`-boxed lifecycle hooks are implemented and verified with unit, `SimHost`, `@budget(max_heap_allocs: 0)`, and 10,000-step randomized conservation tests. Live in-world `ExperienceOrb` interception is intentionally held off (leaving vanilla orbs untouched, with zero hacks or fake stubs) until Marrow core lands `GAP-CLM-01` through `GAP-CLM-04` (see [`PARITY.md`](./PARITY.md)).

## Features (Upstream `26.4.1` Parity Target)

- **Server-side only (`side: .Server`):** Matches upstream Clumps 1.17+. Works on dedicated servers with unmodified vanilla clients and in singleplayer integrated servers. Orb visual sizing uses vanilla's synced `ExperienceOrb.DATA_VALUE` and `getIcon()` tiers (`0..=10`).
- **Multi-value XP orb clumping:** Merges nearby `ExperienceOrb` entities of **different** XP values (bypassing vanilla's `(id - otherId) % 40 == 0` and `value == other.value` checks) into a single orb storing a sorted `(value -> count)` map:
  - Spawn-time merge via `ExperienceOrb.award` / `awardWithDirection` / `tryMergeToExisting` inside `AABB.ofSize(pos, 1.0, 1.0, 1.0)`, resetting `age = 0`.
  - Periodic merge via `ExperienceOrb.scanForMerges` every 20 ticks (`tickCount % 20 == 1`) inside `getBoundingBox().inflate(0.5)`, setting `age = min(self.age, other.age)`.
  - Zero heap allocations for up to 16 distinct XP values (covers all 11 vanilla `getExperienceValue` tiers plus 5 custom values), with bounded spill up to 4,096 distinct values.
- **Instant pickup and exact Mending:** Removes vanilla's 2-tick `takeXpDelay` stall (resets `takeXpDelay = 0`), triggers `ServerPlayer.take(orb, 1)` before `discard()` for the vanilla pickup sound and animation, runs `minecraft:repair_with_xp` (Mending) across the clumped value map with `O(1)` fast-forward once no damaged gear remains, and awards remaining XP (and matching `Player.increaseScore` via `giveExperiencePoints`).
- **Strict conservation and overflow safety:** Uses exact 128-bit unsigned `XpTotal` accounting, `u64` Mending division (preventing `toRepair * amount` `i32` overflow), saturating `DATA_VALUE` at `i32::MAX` (never wrapping negative or shrinking the orb icon), post-merge exact `count` (fixing upstream's stale pre-merge `count`), empty-map resolution to `0` (fixing upstream's `.orElse(1)`), preservation of vanilla `Count > 1` on un-clumped orbs, and recovery from vanilla's signed 16-bit (`i2s`) `Value` NBT truncation on save/reload.
- **Public Blood API (`api.blood`):** `CLUMPS_STORED_VALUES_KEY`, `LEGACY_CLUMPS_STORED_VALUES_KEY`, `DEFAULT_REPAIR_RATIO`, `PickupXpEvent`, `ValueEvent` (fired once per distinct value bucket), `RepairEvent` (fired before vanilla Mending; skips vanilla Mending for that orb when modified), `ClumpsEvents` service, and `DefaultClumpsEvents` layer.
- **No config, commands, or extra content:** Matches upstream `26.4.1` (zero blocks, items, recipes, tags, GUIs, keybinds, commands, configs, or translations).

## Development

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse . -o dist/clumps.clot --compile --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License

MIT. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
