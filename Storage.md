> Part of the [Create: Storage wiki](Home).

**Contents**

- [Storage Boxes](#storage-boxes)
- [Simple Storage Boxes](#simple-storage-boxes)
    - [Simple Storage Box upgrades](#simple-storage-box-upgrades)
- [Simple Storage Network](#simple-storage-network)
- [Reserve Barrel](#reserve-barrel)

---

## Storage Boxes

Compact, filterable containers built to sit on Create production lines.

| Tier                             | Slots |
|----------------------------------|-------|
| Cardboard                        | 48    |
| Industrial Iron · Weathered Iron | 60    |
| Andesite                         | 84    |
| Copper                           | 108   |
| Brass                            | 132   |
| Hardened                         | 156   |

- **Filter:** a Create filter slot controls which items can go in or come out.
- **Front display:** shows the item count and how full the box is. An indicator light shows full, empty, or void mode.
- **Void mode:** right-click the box with a Wrench to toggle it. Extra items are deleted once the box is full.
- **Quick insert:** click the box with items to insert them without opening it.
- **Opening:** sneak-click with an empty hand to open the GUI.

Every tier is mined with a pickaxe (Cardboard also with an axe) and can be picked up with a Wrench.

![Cardboard](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_cardboard.png)
![Industrial Iron](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_industrial_iron.png)
![Weathered Iron](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_weathered_iron.png)
![Andesite](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_andesite.png)
![Copper](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_copper.png)
![Brass](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_brass.png)
![Hardened](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_hardened.png)

---

## Simple Storage Boxes

High-capacity storage for a **single item type**, in every vanilla wood: Oak, Spruce, Birch, Jungle, Acacia, Dark Oak,
Mangrove, Cherry, Bamboo, Crimson and Warped. Pale Oak and Poplar appear when
[VanillaBackport](https://www.curseforge.com/minecraft/mc-mods/vanillabackport) adds those woods, and modded woods are
supported through Every Compat. All woods behave the same.

- **Capacity:** 32 stacks of the stored item. That's 2,048 Oak Logs, 512 Ender Pearls, or 32 Water Buckets.
- **Filter:** set automatically by the first item stored. Use a Wrench on an empty box to clear it.
- **Display:** the front shows the stored item and its count. Wear Engineer's Goggles to see more about enchanted
  items, potions and trimmed armor (the `simpleStorageBoxGoggleInfo` client setting controls this).
- **Connected textures:** with the `simpleStorageBoxConnectedTextures` client setting, boxes of the same wood (and
  optionally their Storage Trim) join into one seamless casing.
- **Opening:** sneak-click with an empty hand to open the GUI.

![Acacia](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_acacia.png)
![Bamboo](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_bamboo.png)
![Birch](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_birch.png)
![Cherry](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_cherry.png)
![Crimson](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_crimson.png)
![Dark Oak](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_dark_oak.png)

![Jungle](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_jungle.png)
![Mangrove](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_mangrove.png)
![Oak](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_oak.png)
![Pale Oak](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_pale_oak.png)
![Spruce](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_spruce.png)
![Warped](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/simple_storage_box_warped.png)

### Simple Storage Box upgrades

Upgrades go in the box's GUI and only work in Simple Storage Boxes.

|                                                                                                                                                         | Upgrade                | Effect                                                                                                                                                        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![Capacity Upgrade](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_upgrade_capacity.png)     | **Capacity Upgrade**   | Doubles capacity. Up to 9 can be installed, for up to 16,384 stacks. One can only be removed while the items still fit without it                             |
| ![Compacting Upgrade](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_upgrade_compacting.png) | **Compacting Upgrade** | Compacts stored items into their highest tier (e.g. nuggets → ingots → blocks). Hold `Ctrl` and scroll, or hold `Tab`, to choose which tier the display shows |
| ![Void Upgrade](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_box_upgrade_void.png)             | **Void Upgrade**       | Deletes extra items once the box is full, so a farm never backs up                                                                                            |

---

## Simple Storage Network

Connect any number of Simple Storage Boxes into one network that players and automation can use from a single block.

| Block                                 | Role                                                                                                                |
|---------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| **Storage Trim**                      | Conduit that links boxes to the network. Comes in every Simple Storage Box wood                                     |
| **Simple Storage Controller**         | The network's hub. Players and automation insert and extract through it. Its light turns on once a box is connected |
| **Simple Storage Interface**          | An extra access point for automation only (hoppers, chutes, funnels). Needs a Controller on the network             |
| **Simple Storage Filtered Interface** | An Interface with a Create filter slot, to control exactly which items pass through                                 |

The Controller searches up to 32 blocks for connected boxes. The range and refresh rate are
[server config options](Config-Reference#storage_network), and blocks from other mods can join the network through
the [`storage_network_block` tag](Datapack-Tags#storage_network_block).

![Storage Controller](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_controller.png)
![Storage Controller connected](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_controller_connected.png)
![Storage Interface](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_interface.png)
![Filtered Storage Interface](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/storage_interface_filtered.png)

![Oak Storage Trim](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/casing_oak.png)
![Spruce Storage Trim](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/casing_spruce.png)
![Birch Storage Trim](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/casing_birch.png)
![Cherry Storage Trim](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/casing_cherry.png)
![Crimson Storage Trim](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/casing_crimson.png)
![Warped Storage Trim](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/casing_warped.png)

---

## Reserve Barrel

A 27-slot barrel that always keeps some of its stock back.

- **Reserve slots:** place items in the 9 slots of the top row and set a minimum amount for each.
- **Automation** can only extract items above those minimums, so a tree farm or drill keeps the saplings or fuel it
  needs while the surplus flows on to connected inventories.
- **Players and Deployers** can always take everything.
- **Void mode:** right-click with a Wrench to toggle it.

![Reserve Barrel](https://raw.githubusercontent.com/ausmez/create-storage-neo-forge/1.21.1-6.0.x/.github/images/reserve_barrel.png)