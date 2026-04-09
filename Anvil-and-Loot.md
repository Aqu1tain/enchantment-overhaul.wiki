# Anvil Rework

The anvil is a maintenance station. No enchantment combining.

| Action | Status |
|---|---|
| Repair (material) | Works — fixed cost, no escalation |
| Rename | Works |
| Slot restoration | Works — repair material restores grindstone penalties |
| Book application | Removed — books go in chiseled bookshelves |
| Item + item combining | Removed |
| Too Expensive | Removed |
| Prior Work Penalty | Removed |

## Slot Restoration

After a grindstone removes enchantments and applies a -1 slot penalty, the anvil can restore the lost slot. Place the item in the left slot and the matching repair material in the right slot.

### Repair Materials

| Item Material | Repair Material |
|---|---|
| Netherite | Netherite Ingot |
| Diamond | Diamond |
| Gold | Gold Ingot |
| Iron / Chainmail | Iron Ingot |
| Copper | Copper Ingot |
| Leather | Leather |
| Wood | Oak Planks |
| Stone | Cobblestone |

### Restoration XP Cost

| Item Material | XP Cost |
|---|---|
| Netherite | 10 levels |
| Diamond | 8 levels |
| Gold / Iron / Chainmail | 5 levels |
| Copper | 3 levels |
| Leather / Wood / Stone | 2 levels |

# Loot Distribution

| Source | Status | Details |
|---|---|---|
| Enchanting Table | Reworked | Catalogue UI, reagent + XP cost |
| Structure loot (books) | Curated | Specific books per structure |
| Structure loot (items) | Slight chance | Small chance of 1 random enchantment at level 1 |
| Fishing | Reworked | No enchanted books or enchanted items, drops reagent materials instead |
| Piglin bartering | Reworked | Soul Speed books only, no enchanted boots |
| Mob equipment | Difficulty-scaled | Limited chance of one enchantment or one smithing upgrade per mob |
| Villager trades (books) | Alive | Librarian, Cleric, Weaponsmith — common books only |
| Crafting repair | Disabled | Anvil is the only repair path |
| /enchant | Intact | Preserved for map makers |

## Pre-Enchanted Loot

Equipment in structure chests has a small chance of spawning with one random enchantment at level 1. The chance is `slot count × 3%`: 9% for 3-slot items, 12% for 4-slot, 15% for 5-slot, 18% for 6-slot. Curses, Mending, and disabled enchantments are excluded.

## Mob Equipment

Mobs may spawn with up to one enchanted piece of gear and up to one smithing upgrade. Both rolls are independent, scaled by world difficulty and regional difficulty.

| Difficulty | Enchant chance | Upgrade chance |
|---|---|---|
| Peaceful | 0% | 0% |
| Easy | 10–20% | 5–12% |
| Normal | 20–35% | 12–22% |
| Hard | 35–60% | 22–40% |

The lower bound applies in a freshly loaded area. The upper bound applies at maximum regional difficulty (long-inhabited chunks, full moon). Only one random equipped slot is rolled per category.

Disable the system with `/gamerule enchantment-overhaul:mob_gear_enchantments false` (default: enabled).

# XP Economy

XP is consumed by four systems:

| System | XP Cost |
|---|---|
| Enchanting Table | 2–10 levels per enchantment (Mending: 8) |
| Smithing Table | 1–12 levels per upgrade |
| Mending | XP orbs repair items instead of filling bar |
| Anvil (slot restoration) | 2–10 levels by material |
