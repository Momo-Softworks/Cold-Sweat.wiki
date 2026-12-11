Cold Sweat adds the following features and mechanics for support with [Tough As Nails](https://www.curseforge.com/minecraft/mc-mods/tough-as-nails):
<br><br>

### Thermoregulator

* Players affected by a thermoregulator are given Cold Sweat's Warmth or Frigidness effect, allowing it to function similarly to the [hearth](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Hearth).

  * The effect is level X (10) by default. This can be configured in `coldsweat/world.toml` ("Thermoregulator Effect Strength").

> Note: Thermoregulator support is only available in 1.20 and later.
<br><br>

### Armor Insulation

* Tough As Nails's leaf and wool armor provide [insulation](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Armor-Insulation) by default. This insulation fills the armor's insulation slots.

  | Armor | Helmet | Chestplate | Leggings | Boots |
  |-------|--------|------------|----------|-------|
  | Leaf (heat) | 2.5 | 3.5 | 3 | 2.5 |
  | Wool (cold) | 3.75 | 5.25 | 4.5 | 3.75 |

  * Values are in cells. Each piece has 5, 7, 6 or 5 partial cells (helmet, chestplate, leggings, boots). Each leaf cell is half full (0.5) and each wool cell is 0.75 full.
