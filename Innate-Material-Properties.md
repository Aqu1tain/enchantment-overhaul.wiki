# Innate Material Properties

Specialized protections are intrinsic properties of armor materials, not enchantments. They replace the removed Protection variants (Fire, Blast, Projectile Protection).

## Resistances

| Material | Resistance | Damage Types |
|---|---|---|
| Copper | Fire | Fire, lava, magma blocks |
| Netherite | Fire | Fire, lava, magma blocks |
| Iron | Projectiles | Arrows, tridents, shulker bullets |
| Chainmail | Projectiles | Arrows, tridents, shulker bullets |
| Diamond | Explosions | Creepers, TNT, beds, respawn anchors |
| Gold | Magic | Potions, Evoker fangs, Warden sonic boom |

Leather has no innate resistance.

## Stacking Formula

Each matching piece reduces incoming damage by 5%. The formula is:

`damage × (1.0 - 0.05 × matching_pieces)`

| Matching Pieces | Damage Reduction |
|---|---|
| 1 | 5% (×0.95) |
| 2 | 10% (×0.90) |
| 3 | 15% (×0.85) |
| 4 (full set) | 20% (×0.80) |

Mixed sets stack additively — 2 Iron + 2 Diamond gives 10% vs projectiles and 10% vs explosions independently.
