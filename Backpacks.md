> Part of the [Create: Storage wiki](Home).

**Contents**

- [Tiers](#tiers)
- [Wearing, opening and placing](#wearing-opening-and-placing)
- [Compartments](#compartments)
- [Upgrades](#upgrades)
- [Jetpack](#jetpack)
    - [Jetpack Modifiers](#jetpack-modifiers)
- [Jukebox buffs](#jukebox-buffs)

---

## Tiers

Every tier has the same number of slots. Higher tiers hold more stacks of each item per slot.

| Tier                     | Stack size per slot |
|--------------------------|---------------------|
| Industrial Iron Backpack | 2×                  |
| Andesite Backpack        | 4×                  |
| Copper Backpack          | 8×                  |
| Brass Backpack           | 16×                 |
| Hardened Backpack        | 32×                 |

![Backpack](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack.png)
![Andesite Backpack](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_andesite.png)
![Copper Backpack](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_copper.png)
![Brass Backpack](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_brass.png)
![Hardened Backpack](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_hardened.png)

---

## Wearing, opening and placing

- **Wear** a backpack in the chest slot, or in the Curios `back` slot when Curios is installed.
- **Open** the worn backpack anywhere with `B`.
- **Place** it as a block. Placed backpacks keep working, including on Create contraptions.
- **Keep on death:** a backpack in the Curios `back` slot stays equipped on death by default (the `keepBackpackOnDeath`
  [server option](Config-Reference#no-section)). One in the main inventory drops as normal.
- **Ammo and Toolboxes:** ranged weapons can draw ammo from the worn backpack, and Create Toolboxes can take items
  from it. Both are client settings, on by default.
- **Recipe viewers:** JEI, EMI and REI can fill crafting grids with ingredients from the backpack.

Backpack models and textures can be fully replaced with a resource pack. See
[Backpack Models](Resource-Pack-Backpack-Models).

---

## Compartments

| Compartment      | Slots | Notes                                                                                                                  |
|------------------|-------|------------------------------------------------------------------------------------------------------------------------|
| **Item storage** | 108   | The main inventory. Hoppers, chutes and funnels can insert into and extract from this compartment only                 |
| **Tool storage** | 24    | Secure, automation can't reach it. Tools, weapons, Elytras and backtanks shift-click here                              |
| **Upgrades**     | 6     | Hold backpack upgrades. `Ctrl` + right-click an upgrade to turn it on or off. Upgrades with settings open a side panel |

---

## Upgrades

All upgrades are crafted from the **Upgrade Template** and work while the backpack is worn. The Magnet, Void, Jukebox
and Portable Workshop upgrades also work from a placed backpack.

|                                                           | Upgrade               | What it does                                                                                                                                                      |
|-----------------------------------------------------------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_magnet.png)        | **Magnet**            | Pulls nearby items into the item storage. 5 blocks by default ([`backpackMagnetRange`](Config-Reference#magnet_upgrade)). A filter chooses which items         |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_itempickup.png)    | **Item Pickup**       | Items you pick up go straight into the item storage instead of your inventory                                                                                     |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_pickblock.png)     | **Pick Block**        | Pick Block takes the block from your backpack when it isn't in your hotbar                                                                                        |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_refill.png)        | **Refill**            | Refills the selected hotbar stack from the item storage as you use it. Items can be excluded with the [`refill_blacklist` tag](Datapack-Tags#refill_blacklist) |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_toolswap.png)      | **Tool Swap**         | Switches to the best tool or weapon from the tool storage when you mine or attack                                                                                 |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_feeder.png)        | **Feeder**            | Eats food from the backpack when you're hungry or your health is low ([thresholds](Config-Reference#feeder_upgrade)). A filter chooses which foods             |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_thirst.png)        | **Thirst**            | Drinks from the backpack when you're thirsty. Requires [Thirst Was Reclaimed](https://www.curseforge.com/minecraft/mc-mods/thirst-was-reclaimed)                  |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_flight.png)        | **Jetpack**           | Flight and hovering, powered by Create backtanks, even underwater. See [Jetpack](#jetpack)                                                                        |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_falling.png)       | **Fall Damage**       | Prevents fall damage while worn                                                                                                                                   |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_oremining.png)     | **Ore Mining**        | Mines a whole connected vein at once. An outline previews the vein. Hold `` ` `` to vein-mine any block, not just ores                                            |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_torchdeployer.png) | **Torch Deployer**    | Places torches from the backpack when the light level drops ([light level and source](Config-Reference#torch_deployer_upgrade))                                |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_jukebox.png)       | **Jukebox**           | Plays music discs from the backpack, with buffs. See [Jukebox buffs](#jukebox-buffs)                                                                              |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_health.png)        | **Mechanical Heart**  | Grants extra hearts. 5 by default ([`healthUpgradeBonus`](Config-Reference#mechanical_heart_upgrade))                                                          |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_crafting.png)      | **Crafting**          | A full crafting grid inside the backpack, using ingredients from the backpack or your inventory                                                                   |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_workshop.png)      | **Portable Workshop** | A built-in Deployer and Mechanical Press for deploying, pressing and polishing recipes on the go. Powered by a backtank                                           |
| ![](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/backpack_upgrade_void.png)          | **Void**              | Deletes items that match its filter as they arrive in the item storage                                                                                            |

Modpacks can disable any upgrade with the
[`disabled_backpack_upgrades` tag](Datapack-Tags#disabled_backpack_upgrades).

---

## Jetpack

- **Fuel:** pressurized air from Create backtanks, worn or stored in the backpack. A gauge shows the remaining flight
  time.
- **Flying:** hold Jump to fly up to 32 blocks above the ground.
- **Hovering:** press `H`, or Jump + Sneak while flying, to hold your height.
- **Alternate hover mode:** with the `jetpackHoverMode` client setting set to `ALTERNATE`, the Jetpack works like
  creative flight. Double-tap Jump to start or stop flying, and hold Jump or Sneak to rise or descend.
- Press `G` to switch the Jetpack on or off without opening the backpack.

### Jetpack Modifiers

Place one modifier in the modifier slot of the Jetpack panel to trade off height, speed and fuel:

| Item                                                                                               | Name                   | Effect                                                                                             |
|----------------------------------------------------------------------------------------------------|------------------------|----------------------------------------------------------------------------------------------------|
| ![jetpack_modifier_propeller.png](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/jetpack_modifier_propeller.png)                   | **Propeller**          | Raises the height limit from 32 blocks to 64 blocks                                                |
| ![jetpack_modifier_encased_fan.png](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/jetpack_modifier_encased_fan.png)               | **Encased Fan**        | Removes the height limit, but uses 10% more fuel for every 16 blocks above 64                      |
| ![jetpack_modifier_blaze_burner.png](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/jetpack_modifier_blaze_burner.png)             | **Blaze Burner**       | Afterburner: flies 50% faster with fire exhaust and uses 75% more fuel, setting nearby mobs alight |
| ![jetpack_modifier_netherite_backtank.png](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/jetpack_modifier_netherite_backtank.png) | **Netherite Backtank** | Increases the capacity of all backtanks in the backpack by 50%                                     |
| ![jetpack_modifier_fluid_valve.png](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/jetpack_modifier_fluid_valve.png)               | **Fluid Valve**        | Uses 30% less fuel, but flies 10% slower                                                           |
| ![jetpack_modifier_firework_rocket.png](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/jetpack_modifier_firework_rocket.png)       | **Firework Rocket**    | Elytra Boost: hold Jump while gliding with an Elytra to fly 50% faster, using 200% more fuel       |

Servers can turn modifiers off with the `jetpackModifiersEnabled`
[server option](Config-Reference#jetpack_upgrade). The slot is then shaded red, and fitted modifiers stop working
but can still be removed.

---

## Jukebox buffs

Discs played by the Jukebox Upgrade give buffs to the wearer and, from a placed backpack, to players nearby.

| Disc                | Buff                                      | Disc         | Buff                                     |
|---------------------|-------------------------------------------|--------------|------------------------------------------|
| 13                  | Phantom Ward (phantoms abort their dives) | Pigstep      | Pacify Piglins                           |
| Cat                 | Repel Creepers                            | Precipice    | Resistance I                             |
| Creator (Music Box) | Regeneration I, Absorption I              | Relic        | Haste I                                  |
| Far                 | Slow Falling I                            | Stal         | Invisibility I                           |
| 5                   | Night Vision I, Regeneration I            | Strad        | Luck II                                  |
| Mall                | Jump Boost II, Speed I                    | Wait         | Water Breathing I                        |
| Mellohi             | Calm Endermen                             | Ward         | Strength II                              |
| Otherside           | Regeneration II                           | Tears        | Fire Resistance I (with VanillaBackport) |
|                     |                                           | Lava Chicken | Speed III (when the disc exists)         |

Any disc, including modded ones, can be given buffs with a datapack. See [Jukebox Buffs](Datapack-Jukebox-Buffs).