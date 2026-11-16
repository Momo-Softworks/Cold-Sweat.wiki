Certain blocks are assigned temperature values, which affect the player's perception of ambient temperature when nearby-- usually within 7 blocks, though some blocks (such as ice and magma blocks) have a shorter range. This effect grows and fades depending on the player's distance from the block.
<br><br>

### Stacking Effectiveness

By default, blocks such as lava and ice will warm or cool the player. This effect is amplified by being near multiple temperature-affecting blocks. However, the effect of multiple blocks used in conjunction has a limit. 

For example, campfires have a stacking effectiveness on the surrounding temperature, but only up to two. Any additional campfires placed will have no effect. This does not hinder the effectiveness of other blocks, so placing a magma block near these two campfires will continue to add to the ambient temperature.
<details>
  <summary>[Expand] <i>Demonstration of diminishing returns for block temperature</i></summary>
  <br>
  <img src="https://imgur.com/UuhTNcz.png" alt="Soulspring Lamp crafting recipe" width="800"/>
  <img src="https://imgur.com/gX6DdxI.png" alt="Soulspring Lamp crafting recipe" width="800"/>
  <br>
</details>
<br>

### Environmental Factors
The temperature-affecting properties of blocks are also affected by external factors. Primarily:

* Solid blocks dampen the effectiveness of these blocks if they obstruct direct line-of-sight to the player. The temperature of the emitting block is divided by the number of solid blocks in the way, up to 3.

* Some block temperatures lose effectiveness in environments that are already very hot or cold. For example, ice will not cool the player below 33 °F (1 °C).

### List of Block Temperatures

<details>
  <summary>[Expand] <i>Heating blocks</i></summary>
  <br>

* **Lava** (30 °F, 17 °C)
  * Reduced for lower levels of lava (i.e. at the edge of flowing lava)
  * Max effect of 200 °F (111 °C)
  * Max temperature of 1000 °F (538 °C)

* **Fire** (25 °F, 14 °C)
  * Max effect of 50 °F (28 °C)
  * Max temperature of 400 °F (204 °C)

* **Campfire** (25 °F, 14 °C)
  * Emits heat only if lit
  * Max effect of 50 °F (28 °C)
  * Max temperature of 400 °F (204 °C)

* **Furnace** (15 °F, 8 °C)
  * Max effect of 40 °F (22 °C)
  * Max temperature of 600 °F (315 °C)

* **Boiler** (15 °F, 8 °C)
  * Emits heat only if lit
  * Max effect of 36 °F (20 °C)
  * Max temperature of 212 °F (100 °C)

* **Magma Block** (20 °F, 11 °C)
  * Range of 3 blocks
  * Max effect of 48 °F (27 °C)

* **Lava Cauldron** (30 °F, 17 °C)
  * Max effect of 200 °F (111 °C)
  * Max temperature of 1000 °F (538 °C)

* **Nether Portal** (14 °F, 8 °C)
  * Warms the surrounding area in the Overworld. In other dimensions, it cools instead.
  * Max effect of 45 °F (25 °C)
  <br>
</details>
<br>

<details>
  <summary>[Expand] <i>Cooling blocks</i></summary>
  <br>

* **Ice** (-10 °F, -6 °C)
  * Range of 4 blocks
  * Max effect of 24 °F (13 °C)
  * Min temperature of 33 °F (1 °C)

* **Packed Ice** (-15 °F, -8 °C)
  * Range of 4 blocks
  * Max effect of 48 °F (27 °C)
  * Min temperature of 16 °F (-9 °C)

* **Blue Ice** (-20 °F, -11 °C)
  * Range of 4 blocks
  * Max effect of 64 °F (36 °C)
  * Min temperature of 0 °F (-18 °C)

* **Other Ice Blocks** (-6 °F, -3 °C)
  * Applies to any other block in the `#minecraft:ice` tag, including non-Vanilla ice blocks
  * Range of 4 blocks
  * Max effect of 27 °F (15 °C)
  * Min temperature of 33 °F (1 °C)

* **Icebox** (-15 °F, -8 °C)
  * Cools only if fueled
  * Max effect of 36 °F (20 °C)
  * Min temperature of 32 °F (0 °C)

* **Soul Fire** (-25 °F, -14 °C)
  * Heats like normal fire if "Cold Soul Fire" is disabled in `coldsweat/world.toml`
  * Max effect of 50 °F (28 °C)

* **Soul Campfire** (-25 °F, -14 °C)
  * Cools only if lit
  * Max effect of 50 °F (28 °C)

* **Nether Portal** (-9 °F, -5 °C)
  * Cools the surrounding area in any dimension other than the Overworld.
  * Max effect of 45 °F (25 °C)
  * Min temperature of 77 °F (25 °C)
  <br>
</details>
<br>
