# Anvil Rework

The anvil is a maintenance workshop. No interaction with enchantments.

| Action | Status |
|---|---|
| Repair (material) | Works — fixed cost, no escalation |
| Rename | Works — 1 level XP fixed |
| Book application | Dead — books are keys for chiseled bookshelves |
| Book + book combining | Dead |
| Item + item combining | Dead |
| Too Expensive | Removed |
| Prior Work Penalty | Removed |

# Loot Distribution

| Source | Status | Details |
|---|---|---|
| Enchanting Table | Reworked | Same block, new UI: catalogue + reagent + lapis + XP |
| Structure loot (items) | Slight chance | Equipment has a small chance to spawn with 1 enchantment (scales with material slots) |
| Structure loot (books) | Curated | Specific books per structure, with overlap across multiple locations |
| Fishing | Dead | No more enchanted items |
| Mob equipment | Dead | Empty enchantment tag override |
| Villager trades (books) | Alive | Librarian, Cleric, Weaponsmith — 50% chance, common books only |
| Villager trades (items) | Alive | Pre-enchanted items respect slot limits |
| /enchant | Intact | Preserved for map makers |

## Pre-Enchanted Loot

Equipment found in any loot table has a slight chance of spawning with one random enchantment at level 1. The chance scales with the item's slot count: ~9% for wood/leather (3 slots), ~12% for iron (4 slots), ~15% for diamond (5 slots), ~18% for gold (6 slots). Curses, Mending, and disabled enchantments are excluded.

# Bait System (Fishing)

Replaces Lure. Fishing rods become simple rods. Craftable baits held in the offhand. Luck of the Sea stays as an enchantment (altering luck is magical).

# XP Economy

XP is the universal equipment progression currency. Consumed by four systems:

| System | XP Consumption | Examples |
|---|---|---|
| Enchanting Table | Levels per enchantment | Fortune III ≈ 8 levels, Fire Aspect I ≈ 2 levels |
| Smithing Table | Levels per upgrade | Copper (1), Iron (3), Gold (5), Diamond (8), Netherite (12) |
| Mending | XP orbs repair instead of filling bar | Each orb = 2 durability, 0 XP for player |
| Anvil (rename) | 1 level fixed | Negligible but exists |

The Mending dilemma: every Mending item drains XP that could go toward a new enchantment or smithing upgrade. Remove Mending gear before farming if you want to save your levels.
