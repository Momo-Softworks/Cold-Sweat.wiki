Cold Sweat adds the following features and mechanics for support with [Create](https://www.curseforge.com/minecraft/mc-mods/create):
<br><br>

### Blaze Burner

* The blaze burner emits heat like other [temperature-affecting blocks](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Block-Temperature). Its strength depends on its current heat level:

  | Heat Level | Temperature | Range | Max Effect |
  |------------|-------------|-------|------------|
  | Smouldering | 5 °F (3 °C) | 3 | 30 °F (17 °C) |
  | Fading | 12 °F (7 °C) | 4 | 30 °F (17 °C) |
  | Kindled | 20 °F (11 °C) | 5 | 45 °F (25 °C) |
  | Seething | 30 °F (17 °C) | 6 | 60 °F (33 °C) |

* The blaze burner will not heat the area above 400 °F (204 °C).
<br><br>

### Netherite Diving Suit

* Wearing a full netherite diving suit (netherite diving helmet, netherite backtank, netherite leggings, and netherite boots or diving boots) grants full immunity to heat, and prevents the player from being cooled by water.

  * While in a hot environment, the suit drains 1 air from the backtank per second. When the backtank runs out of air, this protection is lost.

  * This can be configured in `coldsweat/item.toml` ("Heat Drains Backtank" and "Cold Drains Backtank").

> Note: The netherite diving suit and spout features are not available in 1.16.
<br><br>

### Waterskin

* Empty [waterskins](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Waterskin) can be filled with water by a spout.
