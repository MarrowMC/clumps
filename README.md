# Clumps (Unofficial Marrow Port)

![Clumps cover: giant 8,610 XP clump next to a single 1 XP orb](./docs/cover.webp)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Clumps](https://github.com/jaredlll08/Clumps) (`26.4.1`, commit `76f39599`, MIT) by Jaredlll08, written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Jaredlll08 or BlameJared.

Clumps groups nearby XP orbs of **different** values into a single entity to cut lag around mob farms, smelting, mining, and Bottles o' Enchanting, and lets you pick up the entire clump in one instant touch with zero 2-tick `takeXpDelay` stall.

- **Status:** `v0.0.2` pre-release (100% parity, `33/33` rows in [`PARITY.md`](./PARITY.md)).
- **Compatibility:** Minecraft `26.4.1`, Marrow `v0.3.8+` (verified on `v0.3.9` / `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`, with `MCAT` Mod Menu metadata and icon).
- **Side:** Server-only (`side: .Server`). Unmodified vanilla clients can join a server running Clumps and still see scaled orb sizes and hear pickup sounds.
- **Capabilities:** Minimal `[.WorldRead, .WorldWrite]` (no PC access, no network packets, no client hooks).

## Features

- **Multi-value XP orb clumping:** Merges nearby `ExperienceOrb` entities regardless of XP value or vanilla's `id % 40` group, storing an exact sorted `(value -> count)` map:
  - Spawn-time merge (`ExperienceOrb.award` / `tryMergeToExisting`) inside `AABB.ofSize(pos, 1.0, 1.0, 1.0)`, resetting `age = 0`.
  - Periodic merge (`ExperienceOrb.scanForMerges`, every 20 ticks when `tickCount % 20 == 1`) inside `getBoundingBox().inflate(0.5)`, keeping `age = min(self.age, other.age)`.
  - Zero heap allocations for up to 16 distinct XP values (all 11 vanilla split tiers plus 5 custom values), with bounded spill up to 4,096 distinct values.
- **Scaled orb visuals with zero client mod:** Updates vanilla's synced `DATA_VALUE` so `ExperienceOrb.getIcon()` (`0..=10`) scales the rendered orb automatically (saturating at `i32::MAX` so huge clumps never wrap negative).
- **Instant pickup and exact Mending:** Resets `takeXpDelay = 0`, broadcasts `ServerPlayer.take(orb, 1)` strictly before `discard()` for the vanilla pickup animation and `EXPERIENCE_ORB_PICKUP` sound, runs vanilla/datapack `minecraft:repair_with_xp` (Mending) across every `(value, count)` bucket with `O(1)` fast-forward once no damaged gear remains, and awards all leftover XP and matching `Score` in one call.
- **Lossless save/reload above `32,767` XP:** Stores a CRC-32C-checked `CLMP` v1 binary blob inside each orb's native `26.4.1` `DataComponents.CUSTOM_DATA` (`marrow:mods.clumps`). Restores `DATA_VALUE` and `count` on `onTrackingStart` before the client spawn packet, preventing vanilla's signed 16-bit (`i2s`) `Value` truncation (for example, `50,073` XP reloads as `50,073`, not `-15,463`).
- **Strict conservation and safety:** 128-bit unsigned `XpTotal` accounting, overflow-safe `u64`/`long` Mending math, exact post-merge `count`, preservation of vanilla `Count > 1`, empty-map resolution to `0`, dead/spectator/same-tick-unmirrored/concurrent-player guards, and atomic rollback if a host write fails.
- **Public Blood API (`api.blood`):** `CLUMPS_STORED_VALUES_KEY`, `LEGACY_CLUMPS_STORED_VALUES_KEY`, `DEFAULT_REPAIR_RATIO`, `PickupXpEvent`, `ValueEvent` (fired once per distinct value bucket), `RepairEvent` (fired before vanilla Mending; skips vanilla Mending for that orb when modified), `ClumpsEvents` service, and `DefaultClumpsEvents` layer.
- **No config, commands, or extra content:** Matches upstream `26.4.1` (zero blocks, items, recipes, tags, GUIs, keybinds, commands, configs, or translations).

## Development

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse . -o dist/clumps.clot --compile --release --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License

MIT. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
