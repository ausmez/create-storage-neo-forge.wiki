> **Type:** Config files (TOML)
>
> Part of [Customizing Create: Storage](Customization).

Create: Storage has two config files:

| File                      | Location                                          | Who it applies to                    |
|---------------------------|---------------------------------------------------|--------------------------------------|
| `fxntstorage-server.toml` | `<world>/serverconfig/` (a server's world folder) | Every player on that world or server |
| `fxntstorage-client.toml` | `config/` in each player's game folder            | That player only                     |

**Modpacks:** to ship server defaults, put a copy of `fxntstorage-server.toml` in the pack's `defaultconfigs/` folder.
New worlds start with it. Client defaults can be shipped directly in `config/`.

The headings below match the `[sections]` in each file.

---

## Server config

### `[jetpack_upgrade]`

| Key                       | Default | Description                                                                                                                                                    |
|---------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `jetpackMiningPenalty`    | `true`  | Slow mining while flying or hovering with the Jetpack                                                                                                          |
| `jetpackAllowVoidFlight`  | `false` | Allow Jetpack flight over the void in The End dimension                                                                                                        |
| `jetpackModifiersEnabled` | `true`  | Allow Jetpack Modifiers. `false` will shade the modifier slot red and stop it from accepting modifiers. Fitted modifiers stop working but can still be removed |

> **Elytra Boost** has been reworked into the **Firework Rocket** Jetpack Modifier, so the old `elytraBoostEnabled`,
> `elytraBoostMultiplier` and `elytraBoostSpeedMultiplier` options were removed in 1.3.6. Turning off
> `jetpackModifiersEnabled` also turns off Elytra Boost.

### `[jukebox_upgrade]`

| Key                   | Default | Range | Description                                                                        |
|-----------------------|---------|-------|------------------------------------------------------------------------------------|
| `jukeboxBuffsEnabled` | `true`  |       | Enables the [Jukebox buffs](Datapack-Jukebox-Buffs) system on the server        |
| `jukeboxBuffRange`    | `16`    | 1–64  | Range (in blocks) from a **placed** backpack that buffs will be applied to players |
| `jukeboxNotesEnabled` | `true`  |       | Music note particles shown above a **placed** backpack that is playing             |

### `[magnet_upgrade]`

| Key                   | Default | Range | Description                         |
|-----------------------|---------|-------|-------------------------------------|
| `backpackMagnetRange` | `5`     | 2–16  | Magnet Upgrade pull range in blocks |

### `[mechanical_heart_upgrade]`

| Key                  | Default | Range | Description                                                                |
|----------------------|---------|-------|----------------------------------------------------------------------------|
| `healthUpgradeBonus` | `5`     | 0–50  | Extra hearts from the Mechanical Heart Upgrade. **Needs a world restart.** |

### `[workshop_upgrade]`

| Key                    | Default | Range | Description                                                                               |
|------------------------|---------|-------|-------------------------------------------------------------------------------------------|
| `workshopKineticSpeed` | `32`    | 1–256 | Rotation speed given to the Portable Workshop's machine. Higher value = faster processing |

### `[ore_mining_upgrade]`

| Key                       | Default | Range | Description                                                                                                                                                               |
|---------------------------|---------|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mineOresOnly`            | `false` |       | Force **Mine Ores Only** for every player, so only blocks in [`ore_mining_block`](Datapack-Tags#ore_mining_block) are vein-mined. Overrides the player's panel setting |
| `oreminingPreviewOreVein` | `true`  |       | Allow the ore vein outline preview. `false` turns it off for every player                                                                                                 |

### `[storage_box]`

| Key                    | Default | Description                                                                               |
|------------------------|---------|-------------------------------------------------------------------------------------------|
| `storageBoxUpdateTime` | `20`    | Ticks between Storage Box item count and block state updates. Higher = better performance |

### `[storage_network]`

| Key                              | Default | Range | Description                                                                |
|----------------------------------|---------|-------|----------------------------------------------------------------------------|
| `simpleStorageNetworkRange`      | `32`    | 8–64  | How far, in blocks, a Storage Controller searches for connected storage    |
| `simpleStorageNetworkUpdateTime` | `20`    |       | Ticks between checks that refresh controllers' and interfaces' connections |

### No section

| Key                   | Default | Description                                                                                             |
|-----------------------|---------|---------------------------------------------------------------------------------------------------------|
| `keepBackpackOnDeath` | `true`  | Keep a backpack equipped in the Curios back slot on death. A backpack in the main inventory still drops |

---

## Client config

Most client options are player preferences for how their own upgrades behave. Options marked **Synced** are sent to
the server when the player joins or changes them, as the server needs them to run that player's upgrades.

### `[feeder_upgrade]`

| Key                     | Default | Range | Synced | Description                                                            |
|-------------------------|---------|-------|--------|------------------------------------------------------------------------|
| `feederHealthThreshold` | `80`    | 1–100 | Yes    | Eat when health falls below this percentage, whatever the hunger level |
| `feederHungerLevel`     | `18`    | 1–20  | Yes    | Eat when hunger falls below this value. 1 point is half a drumstick    |

### `[thirst_upgrade]`

| Key           | Default | Range | Synced | Description                                                          |
|---------------|---------|-------|--------|----------------------------------------------------------------------|
| `thirstLevel` | `18`    | 1–20  | Yes    | Drink when thirst falls below this value. Needs Thirst Was Reclaimed |

### `[jetpack_upgrade]`

| Key                | Default    | Synced | Description                                                                                                                                                 |
|--------------------|------------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `jetpackHoverMode` | `ORIGINAL` | Yes    | `ORIGINAL`: hover holds a fixed height. `ALTERNATE`: creative-style flight. Double-tap Jump to start or stop flying, then Jump to rise and Sneak to descend |

### `[jukebox_upgrade]`

| Key                   | Default | Synced | Description                                                                  |
|-----------------------|---------|--------|------------------------------------------------------------------------------|
| `jukeboxNotesEnabled` | `true`  | Yes    | Music note particles show around the player while their backpack plays music |

### `[refill_upgrade]`

| Key               | Default | Synced | Description                                                                                                                                                       |
|-------------------|---------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `refillBlacklist` | `[]`    | Yes    | Block IDs the Refill Upgrade ignores. `namespace:*` covers a whole mod. For a pack-wide list, use the [`refill_blacklist` tag](Datapack-Tags#refill_blacklist) |

### `[tool_swap_upgrade]`

| Key                    | Default                          | Synced | Description                                                                        |
|------------------------|----------------------------------|--------|------------------------------------------------------------------------------------|
| `prefersSilkTouchList` | Vanilla ores, stone, grass, etc. | Yes    | Blocks for which the Tool Swap Upgrade picks a Silk Touch tool if one is available |

### `[torch_deployer_upgrade]`

| Key                        | Default       | Range | Synced | Description                                                  |
|----------------------------|---------------|-------|--------|--------------------------------------------------------------|
| `torchDeployerCooldown`    | `20`          | 0+    | Yes    | Ticks between torch placement attempts (20 ticks = 1 second) |
| `torchDeployerLightLevel`  | `2`           | 0–15  | Yes    | Place a torch when the light level is at or below this       |
| `torchDeployerLightSource` | `BLOCK_LIGHT` |       | Yes    | Which light to measure: `BLOCK_LIGHT` or `SKY_LIGHT`         |

### `[workshop_upgrade]`

| Key                       | Default | Synced | Description                                                                 |
|---------------------------|---------|--------|-----------------------------------------------------------------------------|
| `workshopFlywheelVisuals` | `true`  | No     | Show the spinning flywheels on backpacks with the Portable Workshop         |
| `workshopSounds`          | `true`  | No     | Play mechanical press and deployer sounds while the Portable Workshop works |

### `[simple_storage_box]`

| Key                                 | Default       | Synced | Description                                                                                                                |
|-------------------------------------|---------------|--------|----------------------------------------------------------------------------------------------------------------------------|
| `simpleStorageBoxGoggleInfo`        | `ONLY_TAGGED` | No     | Goggle overlay for stored items: `OFF`, `ONLY_TAGGED` (enchanted items, potions, trimmed armor, etc.) or `ALL_ITEMS`       |
| `simpleStorageBoxConnectedTextures` | `OFF`         | No     | Connected casing textures: `OFF`, `BOXES_ONLY` (same-wood boxes connect) or `BOXES_AND_TRIM` (also same-wood Storage Trim) |

### No section

| Key                            | Default | Synced | Description                                                           |
|--------------------------------|---------|--------|-----------------------------------------------------------------------|
| `checkBackpackForProjectiles`  | `true`  | Yes    | Bows and other ranged weapons can use ammo from the equipped backpack |
| `checkBackpackForToolboxItems` | `true`  | Yes    | Create Toolboxes can take items straight from the equipped backpack   |