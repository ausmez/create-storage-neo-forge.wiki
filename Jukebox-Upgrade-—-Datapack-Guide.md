This page explains how to use a datapack to add, modify, or override the buffs applied by the **Backpack Jukebox Upgrade** when a music disc is played.

---

## Overview

The Jukebox Upgrade applies mob effects to players when a music disc plays. These song-to-effect mappings are defined in JSON files loaded as a data-driven resource — meaning any mod or datapack can add entries for new songs, modify existing ones, or remove built-in ones by overriding the file.

---

## File Location

Place your JSON files in the following directory inside your datapack or mod's resources:

```
data/<your_namespace>/jukebox_songs/<filename>.json
```

- `<your_namespace>` — your mod ID or datapack namespace (e.g. `mymod`)
- `<filename>` — any name you choose; it is only used for identification in logs

**To override a built-in Create: Storage entry**, use the `fxntstorage` namespace and match the filename:

```
data/fxntstorage/jukebox_songs/cat.json   ← overrides the built-in Cat disc entry
```

---

## JSON Schema

```json
{
  "song": "namespace:song_id",
  "player_only": false,
  "effects": [
    {
      "effect": "namespace:effect_id",
      "amplifier": 0
    }
  ]
}
```

### Fields

#### `song` — *string, required*

The resource location of the jukebox song to bind this entry to. This must match the ID registered in the `minecraft:jukebox_song` registry — **not** the disc item ID.

**Vanilla disc song IDs use the `minecraft` namespace:**

| Disc Item | Song ID |
| --- | --- |
| Music Disc (Cat) | `minecraft:cat` |
| Music Disc (Far) | `minecraft:far` |
| Music Disc (Mall) | `minecraft:mall` |
| Music Disc (Mellohi) | `minecraft:mellohi` |
| Music Disc (Stal) | `minecraft:stal` |
| Music Disc (Strad) | `minecraft:strad` |
| Music Disc (Ward) | `minecraft:ward` |
| Music Disc (11) | `minecraft:eleven` |
| Music Disc (13) | `minecraft:thirteen` |
| Music Disc (Blocks) | `minecraft:blocks` |
| Music Disc (Chirp) | `minecraft:chirp` |
| Music Disc (Wait) | `minecraft:wait` |
| Music Disc (Otherside) | `minecraft:otherside` |
| Music Disc (5) | `minecraft:five` |
| Music Disc (Pigstep) | `minecraft:pigstep` |
| Music Disc (Relic) | `minecraft:relic` |
| Music Disc (Precipice) | `minecraft:precipice` |
| Music Disc (Tears) | `minecraft:tears` |
| Music Disc (Creator) | `minecraft:creator` |
| Music Disc (Creator (Music Box)) | `minecraft:creator_music_box` |

For discs added by other mods, use that mod's registered jukebox song ID — check the mod's source or a recipe viewer.

---

#### `player_only` — *boolean, optional, default: `false`*

When `true`, buffs from this entry apply **only** when the backpack is **worn** by a player. If the backpack is placed in the world as a block, these buffs will not be applied to nearby players — the entry is skipped entirely for block-mode playback.

When `false` (the default), buffs apply in both worn and block-mode contexts.

---

#### `effects` — *array, required*

A list of mob effects to apply when the song plays. **Maximum 3 effects per song.** If more than 3 are defined, the extras are ignored and a warning is logged.

Duplicate effects within the same entry (same `effect` ID) are deduplicated — only the first occurrence is kept.

Each element in the array is an effect object:

##### `effect` — *string, required*

The resource location of the mob effect to apply. Can be any registered mob effect — vanilla, from Create: Storage, or from another mod.

**Common vanilla effects:**

| Effect ID | Name |
| --- | --- |
| `minecraft:speed` | Speed |
| `minecraft:slowness` | Slowness |
| `minecraft:haste` | Haste |
| `minecraft:strength` | Strength |
| `minecraft:jump_boost` | Jump Boost |
| `minecraft:regeneration` | Regeneration |
| `minecraft:resistance` | Resistance |
| `minecraft:fire_resistance` | Fire Resistance |
| `minecraft:water_breathing` | Water Breathing |
| `minecraft:night_vision` | Night Vision |
| `minecraft:slow_falling` | Slow Falling |
| `minecraft:luck` | Luck |
| `minecraft:hero_of_the_village` | Hero of the Village |

**Create: Storage custom effects** (applied by built-in disc entries):

| Effect ID | Name | Description                                                        |
| --- | --- |--------------------------------------------------------------------|
| `fxntstorage:repel_creepers` | Repel Creepers | Creepers flee and refuse to target players                         |
| `fxntstorage:pacify_piglins` | Pacify Piglins | Piglins no longer attack on sight (same effect as wearing gold)    |
| `fxntstorage:calm_endermen` | Calm Endermen | Endermen won't get angry when looking at players (unless attacked) |

##### `amplifier` — *integer, optional, default: `0`*

The effect amplifier. `0` = level I, `1` = level II, `2` = level III, and so on. The same scale used by vanilla commands and potions.

---

## How Buffs Are Applied

Understanding when and how buffs activate helps you choose appropriate effects.

### Worn backpack

When the disc is **playing in a worn backpack**, buffs are applied to the wearer **indefinitely** (infinite duration). They are removed immediately when the disc stops or is swapped out.

Because the duration is infinite, the effect icon will appear in the player's HUD with no timer — the same as a beacon effect.

### Placed backpack (block mode)

When the disc is **playing in a backpack placed in the world**, buffs are applied to all players within range (default **16 blocks**, configurable via `jukeboxBuffRange`) every **40 ticks** (2 seconds). Each application lasts **120 ticks** (6 seconds), giving a 3-second grace window before the effect expires between refreshes.

A worn backpack's infinite-duration buff takes priority — if a player already has the same effect from a worn backpack, the block-mode application is skipped for that effect.

### Effect flags

All applied effects are flagged as **ambient** (reduced particle frequency, as with beacon effects) and **visible** (the icon appears in the HUD).

---

## Configuration

Server operators can control the buff system via the mod's server config (`fxntstorage-server.toml`):

| Config Key | Default | Description |
| --- | --- | --- |
| `jukeboxBuffsEnabled` | `true` | Enables or disables the entire buff system |
| `jukeboxBuffRange` | `16` | Block-mode buff range in blocks (1–64) |
| `jukeboxNotesEnabled` | `true` | Music note particles on block-mode backpacks |

If `jukeboxBuffsEnabled` is `false`, no buffs are applied regardless of datapack entries. Datapacks do not need to account for this.

---

## Examples

### Single effect — custom disc from another mod

```json
{
  "song": "mymod:my_custom_disc",
  "effects": [
    {
      "effect": "minecraft:haste",
      "amplifier": 1
    }
  ]
}
```

**File path:** `data/mymod/jukebox_songs/my_custom_disc.json`

Applies **Haste II** when `mymod:my_custom_disc` plays.

---

### Multiple effects — vanilla disc

```json
{
  "song": "minecraft:ward",
  "effects": [
    {
      "effect": "minecraft:resistance",
      "amplifier": 0
    },
    {
      "effect": "minecraft:regeneration",
      "amplifier": 0
    }
  ]
}
```

**File path:** `data/mymod/jukebox_songs/ward.json`

Applies **Resistance I** and **Regeneration I** when the Ward disc plays. Since this uses a different namespace (`mymod`), it is additive — it does not remove the built-in `fxntstorage` Ward entry if one exists.

---

### Override a built-in entry

```json
{
  "song": "minecraft:cat",
  "effects": [
    {
      "effect": "minecraft:luck",
      "amplifier": 0
    }
  ]
}
```

**File path:** `data/fxntstorage/jukebox_songs/cat.json`

Replaces the built-in Cat disc entry (which normally applies `fxntstorage:repel_creepers`) with **Luck I** instead. Data packs loaded after the mod's resources override the file completely.

---

### Using a custom mod effect

```json
{
  "song": "minecraft:pigstep",
  "effects": [
    {
      "effect": "mymod:gold_affinity",
      "amplifier": 0
    }
  ]
}
```

**File path:** `data/mymod/jukebox_songs/pigstep_mymod.json`

If `mymod:gold_affinity` is a registered mob effect, it will be applied whenever Pigstep plays. The effect does not need to come from this mod.

---

## Important Notes

- **One entry per file, one `song` per entry.** The `song` field identifies which disc triggers the buffs. If two files in the same namespace reference the same song ID, the last one loaded wins and a warning may be logged.
- **Invalid effect IDs are silently skipped.** If the effect does not exist in the registry at the time the buff is applied, nothing happens. The error is logged when the song plays, not at load time.
- **Invalid song IDs are silently skipped at load time.** The song ID is not validated against the jukebox song registry on load — only when a disc is actually played. If the song ID does not exist, the entry is simply never triggered.
- **The filename does not matter** for functionality; only the `song` field determines which disc triggers the entry. Use descriptive names to avoid confusion.
- Restart is required after modifying datapack files in a running world.

