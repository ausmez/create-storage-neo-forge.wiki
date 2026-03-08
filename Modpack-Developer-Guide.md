This page covers most things modpack developers need to customize Create: Storage behavior through datapacks, including all tags exposed by the mod, their effects, and how to extend or override them.

---

## Overview

Create: Storage exposes several data-driven systems:

- **Block and item tags** — control upgrade behavior, network detection, tool compatibility, and more
- **Jukebox song entries** — data-driven JSON files that map discs to backpack buff effects
- **Config files** — server and client TOML files that govern numeric limits, toggles, and per-feature behavior

All tag paths use the `fxntstorage` namespace unless otherwise noted.

---

## Block Tags

### `fxntstorage:backpack`

**Members:** All backpack block variants (basic, andesite, copper, brass, hardened)

**Effect:** Marks a block as a backpack. Blocks in this tag are automatically excluded from Create's Symmetry Wand (they are added to `fxntstorage:symmetry_wand_blacklist`).

**When to add entries:** If you are adding a custom backpack block to the game, add it to this tag so it integrates correctly with symmetry wand exclusion.

---

### `fxntstorage:storage_box`

**Members:** All Storage Box tiers — Cardboard, basic, Weathered, Andesite, Copper, Brass, Hardened

**Effect:** Marks a block as a Storage Box. Blocks in this tag:
- Are mineable with a **pickaxe** (`minecraft:mineable/pickaxe`)
- Are picked up by a **Create wrench** (`create:wrench_pickup`)
- Are excluded from Create's **Symmetry Wand** (`fxntstorage:symmetry_wand_blacklist`)

---

### `fxntstorage:simple_storage_box`

**Members:** All wood-typed Simple Storage Box variants (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, bamboo, crimson, warped, pale oak)

**Effect:** Marks a block as a Simple Storage Box. Blocks in this tag:
- Count as **storage network components** (are part of `fxntstorage:storage_network_block`)
- Are mineable with an **axe** (`minecraft:mineable/axe`)
- Are picked up by a **Create wrench** (`create:wrench_pickup`)
- Are excluded from Create's **Symmetry Wand** (`fxntstorage:symmetry_wand_blacklist`)

---

### `fxntstorage:storage_trim`

**Members:** All wood-typed Storage Trim variants (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, bamboo, crimson, warped, pale oak)

**Effect:** Marks a block as a Storage Trim. Blocks in this tag:
- Count as **storage network components** (are part of `fxntstorage:storage_network_block`)
- Are mineable with an **axe** (`minecraft:mineable/axe`)
- Count as a **Create casing** (`create:casing`) — they can be used in Create multiblock structures that accept casings

---

### `fxntstorage:storage_network_block`

**Members:** `#fxntstorage:simple_storage_box`, `#fxntstorage:storage_trim`, `fxntstorage:storage_controller`, `fxntstorage:storage_interface`, `fxntstorage:storage_interface_filtered`

**Effect:** This is the primary tag used by the **Storage Network** pathfinding logic. When the controller scans for connected components, it walks adjacent blocks and treats any block in this tag as a valid network node.

**When to add entries:** If you add a custom block that should participate in the storage network (e.g. a custom storage node from another mod), adding it to this tag will cause the controller to recognize and traverse it. Note that the block must also implement the appropriate storage inventory interface to actually contribute items to the network.

> **Warning:** Adding arbitrary blocks to this tag will make the network scanner traverse them. Only add blocks that are intended to be part of the network.

---

### `fxntstorage:ore_mining_block`

**Default members:** `#c:ores` (the NeoForge common ores tag)

**Effect:** Used by the **Ore Mining Upgrade** to determine which blocks count as "ore" for vein mining. This tag is checked in two scenarios:

1. When the server config option `oreminingOresOnly` is `true`, only blocks in this tag will be vein-mined (otherwise any connected block of the same type is mined).
2. When traversing a vein, neighbor blocks are only queued if they match the same block **and** are in this tag (when `oreminingOresOnly` is disabled per-player but vein mode is active).

**When to add entries:** Add custom ore blocks from your modpack to this tag if they are not already covered by `#c:ores`. This ensures the Ore Mining Upgrade recognizes them as ores for vein mining.

**Example datapack file:** `data/yourpack/tags/block/fxntstorage/ore_mining_block.json`

```json
{
  "values": [
    "mymod:ruby_ore",
    "mymod:deepslate_ruby_ore"
  ]
}
```

---

### `fxntstorage:breakable_with_any_tool`

**Default members:** Glass blocks, glass panes, beds, candles, corals, carpets, wool, beacon, honeycomb block, lever, turtle egg, sniffer egg, cactus, froglights, glowstone, redstone lamp, sea lantern, dragon egg

**Effect:** Used by two upgrades:

- **Tool Swap Upgrade** — blocks in this tag are treated as not requiring a specific tool for drops. The upgrade will not swap to a "correct" tool before breaking them.
- **Ore Mining Upgrade** — blocks in this tag bypass the "correct tool required" check, allowing the upgrade to break them regardless of the equipped tool.

**When to add entries:** Add blocks that drop their item regardless of tool (i.e. have no `requires_correct_tool_for_drops` requirement) so the Tool Swap and Ore Mining upgrades handle them correctly. For example, decorative blocks from other mods that behave like glass or wool.

**Example:**

```json
{
  "values": [
    "mymod:decorative_glass_panel"
  ]
}
```

---

### `fxntstorage:symmetry_wand_blacklist`

**Default members:** `#fxntstorage:backpack`, `#fxntstorage:storage_box`, `#fxntstorage:simple_storage_box`, `#minecraft:shulker_boxes`, `#create:toolboxes`

**Effect:** Blocks in this tag are excluded from Create's **Symmetry Wand**. When a player places or breaks a block in this tag, the symmetry wand action is canceled. This prevents storage containers with inventories from being duplicated or destroyed by mirror placement.

**When to add entries:** Add any inventory-bearing block from your modpack that should not be mirrored by the Symmetry Wand.

---

## Item Tags

### `fxntstorage:backpack`

**Members:** All backpack item variants (basic, andesite, copper, brass, hardened)

**Effect:** Identifies backpack items. This tag is also forwarded to `curios:back`, making all backpacks equippable in the Curios back slot.

---

### `fxntstorage:storage_box`

**Members:** All Storage Box item variants

**Effect:** Identifies Storage Box items for recipe ingredients and other item checks.

---

### `fxntstorage:storage_box_upgrade`

**Members:** `fxntstorage:storage_box_capacity_upgrade`, `fxntstorage:storage_box_void_upgrade`

**Effect:** Identifies upgrades that can be inserted into Storage Boxes. Used in recipe ingredients.

---

### `fxntstorage:backpack_upgrade`

**Members:** All active backpack upgrade items (magnet, pick block, item pickup, flight/jetpack, refill, feeder, tool swap, fall damage, ore mining, torch deployer, jukebox, mechanical heart) plus `#fxntstorage:backpack_upgrade_deactivated`

**Effect:** Identifies all items that are valid backpack upgrades. Used in recipe ingredients and upgrade slot validation.

---

### `fxntstorage:backpack_upgrade_deactivated`

**Members:** The deactivated variants of all upgrade items (e.g. `fxntstorage:backpack_magnet_upgrade_deactivated`)

**Effect:** Identifies deactivated (inactive) upgrade items. These are included in `fxntstorage:backpack_upgrade` so they are still recognized as upgrades when in the backpack's upgrade slots.

---

### `fxntstorage:refill_blacklist`

**Default members:** *(empty — no items blacklisted by default)*

**Effect:** Items in this tag are **never refilled** by the **Refill Upgrade**, regardless of the per-player config list. This is the datapack-level blacklist; the config file provides an additional per-player blacklist.

**When to add entries:** Add items from your modpack that should never be auto-refilled. Common candidates: items that behave unexpectedly when stacked from the backpack, or consumables with special on-pickup logic.

**Example:**

```json
{
  "values": [
    "mymod:special_block",
    "#mymod:precious_blocks"
  ]
}
```

> **Note:** The config-level refill blacklist (in `fxntstorage-client.toml` under `refillBlacklist`) supports exact IDs and `namespace:*` wildcards, but only applies per-client. The tag is the correct way to enforce a pack-wide blacklist regardless of client settings.

---

## Third-Party Tags Contributed To

Create: Storage adds entries to the following tags owned by other mods/namespaces. You can extend these independently via your own datapack.

| Tag | Namespace | What is added |
| --- | --- | --- |
| `minecraft:mineable/axe` | `minecraft` | Cardboard Storage Box, all Simple Storage Boxes, all Storage Trims |
| `minecraft:mineable/pickaxe` | `minecraft` | Passer, Smart Passer, Controller, Interface, Filtered Interface, all Storage Boxes |
| `create:wrench_pickup` | `create` | Passer, Smart Passer, Controller, Interface, Filtered Interface, all Storage Boxes, all Simple Storage Boxes |
| `create:casing` | `create` | All Storage Trims |
| `toms_storage:inventory_connector_skip` | `toms_storage` | Controller, Interface, Filtered Interface — prevents Tom's Storage connectors from treating these as accessible inventories |
| `curios:back` | `curios` | All backpacks (via `#fxntstorage:backpack`) |

---

## Data-Driven Resources

### Jukebox Buff Entries

The **Backpack Jukebox Upgrade** uses a fully data-driven system for mapping music discs to mob effect buffs. These are loaded from:

```
data/<namespace>/jukebox_songs/<filename>.json
```

See the dedicated guide for full schema documentation, examples, and override instructions:

**[Jukebox Upgrade — Custom Buff Data Pack Guide](jukebox-buff-datapack.md)**

---

## Configuration Reference

Create: Storage ships two config files. These are not datapack-based, but are relevant to modpack developers when distributing a `defaultconfigs/` preset.

### Server Config — `fxntstorage-server.toml`

Applies to all players on the server.

| Key | Default | Description |
| --- | --- | --- |
| `elytraBoostEnabled` | `true` | Allow the Jetpack Upgrade to boost Elytra gliding |
| `elytraBoostMultiplier` | `4` | Fuel consumption multiplier during Elytra boost (1–10) |
| `elytraBoostSpeedMultiplier` | `1.5` | Speed multiplier during Elytra boost (1.0–5.0) |
| `jetpackMiningPenalty` | `true` | Apply mining speed penalty while flying with the Jetpack |
| `jetpackAllowVoidFlight` | `false` | Allow flight upgrade over the void in The End |
| `jukeboxBuffsEnabled` | `true` | Enable the Jukebox Upgrade buff system entirely |
| `jukeboxBuffRange` | `16` | Range (in blocks) for block-mode Jukebox buffs (1–64) |
| `jukeboxNotesEnabled` | `true` | Show music note particles on placed backpacks playing a disc |
| `backpackMagnetRange` | `5` | Magnet Upgrade item pull range in blocks (2–16) |
| `healthUpgradeBonus` | `5` | Bonus hearts granted by the Mechanical Heart Upgrade (0–50) — **requires world restart** |
| `oreminingOresOnly` | `false` | Force Ore Mining Upgrade to only vein-mine blocks in `fxntstorage:ore_mining_block` |
| `oreminingPreviewOreVein` | `true` | Allow the ore vein outline preview when looking at an ore |
| `storageBoxUpdateTime` | `20` | Ticks between Storage Box block count and state updates (higher = better performance) |
| `simpleStorageNetworkRange` | `32` | Max block distance the storage network scans from the controller (8–64) |
| `simpleStorageNetworkUpdateTime` | `20` | Ticks between network component refresh checks |
| `keepBackpackOnDeath` | `true` | Keep backpack in Curios slot on death (does not keep backpack in inventory) |

### Client Config — `fxntstorage-client.toml`

Set per-player but **synced to the server** for several settings. In a modpack, you can pre-populate these via `defaultconfigs/`.

| Key | Default | Description |
| --- | --- | --- |
| `feederHealthThreshold` | `80` | Feeder activates when health % falls below this value (1–100) |
| `feederHungerLevel` | `18` | Feeder activates when hunger falls below this value in half-drumstick units (1–20) |
| `jukeboxNotesEnabled` | `true` | Show music note particles (client-side toggle, synced) |
| `refillBlacklist` | `[]` | Item IDs or `namespace:*` wildcards ignored by the Refill Upgrade |
| `prefersSilkTouchList` | *(ores, stone, etc.)* | Block IDs where the Tool Swap Upgrade prefers a Silk Touch tool |
| `torchDeployerCooldown` | `20` | Ticks between torch placement attempts (0 = no cooldown) |
| `torchDeployerLightLevel` | `2` | Light level at or below which a torch is placed (0–15) |
| `torchDeployerLightSource` | `BLOCK_LIGHT` | Which light source to measure: `BLOCK_LIGHT` or `SKY_LIGHT` |
| `checkBackpackForProjectiles` | `true` | Allow ranged weapons to consume ammo from the equipped backpack |
| `checkBackpackForToolboxItems` | `true` | Allow Create Toolboxes to pull items from the equipped backpack |
| `simpleStorageGoggleInfo` | `ONLY_TAGGED` | Goggle overlay for Simple Storage Boxes: `OFF`, `ONLY_TAGGED`, or `ALL_ITEMS` |

---

## Common Modpack Customisations

### Adding a custom ore to vein mining

Add the ore to `fxntstorage:ore_mining_block`:

```
data/yourpack/tags/block/fxntstorage/ore_mining_block.json
```
```json
{
  "values": [
    "mymod:tin_ore",
    "mymod:deepslate_tin_ore"
  ]
}
```

### Preventing a block from being refilled by the backpack

Add it to `fxntstorage:refill_blacklist`:

```
data/yourpack/tags/item/fxntstorage/refill_blacklist.json
```
```json
{
  "values": [
    "mymod:unstable_block"
  ]
}
```

### Excluding a block from the Symmetry Wand

Add it to `fxntstorage:symmetry_wand_blacklist`:

```
data/yourpack/tags/block/fxntstorage/symmetry_wand_blacklist.json
```
```json
{
  "values": [
    "mymod:my_storage_block"
  ]
}
```

### Disabling the Jukebox buff system entirely

In `fxntstorage-server.toml` (or `defaultconfigs/fxntstorage-server.toml`):

```toml
[jukebox_upgrade]
    jukeboxBuffsEnabled = false
```

### Adding a custom disc buff

See [Jukebox Upgrade — Datapack Guide](https://github.com/ausmez/create-storage-neo-forge/wiki/Jukebox-Upgrade-%E2%80%94-Datapack-Guide).