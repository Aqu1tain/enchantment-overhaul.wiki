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

# Loot Distribution

| Source | Status | Details |
|---|---|---|
| Enchanting Table | Reworked | Catalogue UI, reagent + XP cost |
| Structure loot (books) | Curated | Specific books per structure |
| Structure loot (items) | Slight chance | Small chance of 1 random enchantment at level 1 |
| Fishing | Reworked | No enchanted books or enchanted items, drops reagent materials instead |
| Piglin bartering | Reworked | Soul Speed books only, no enchanted boots |
| Mob equipment | Difficulty-scaled | Limited chance of one enchantment or one smithing upgrade per mob, scales with difficulty |
| Villager trades (books) | Alive | Librarian, Cleric, Weaponsmith — common books only |
| Crafting repair | Disabled | Anvil is the only repair path |
| /enchant | Intact | Preserved for map makers |

## Pre-Enchanted Loot

Equipment in structure chests has a small chance of spawning with one random enchantment at level 1. Chance scales with item's slot count: ~9% for 3-slot items, ~15% for 5-slot items, ~18% for 6-slot items. Curses, Mending, and disabled enchantments are excluded.

## Mob Equipment

Mobs may spawn with up to one enchanted piece of gear and up to one smithing upgrade. Both rolls are independent and scaled by world difficulty plus regional difficulty. Hard mode at full regional difficulty caps around 60% enchant chance and 40% upgrade chance per mob; easy mode caps around 20% / 12%.

Disable the entire system with `/gamerule enchantment-overhaul:mobGearEnchantments false`.

# XP Economy

XP is consumed by four systems:

| System | XP Cost |
|---|---|
| Enchanting Table | 2-10 levels per enchantment (Mending: 8) |
| Smithing Table | 1-12 levels per upgrade |
| Mending | XP orbs repair items instead of filling bar |
| Anvil | Slot restoration costs 2-10 levels by material |
