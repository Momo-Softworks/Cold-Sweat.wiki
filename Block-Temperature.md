Certain blocks are assigned temperature values, which affect the player's perception of ambient temperature when nearby-- usually within 7 blocks. This effect grows and fades depending on the player's distance from the block.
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

* Some block temperatures lose effectiveness in environments that are already very hot or cold. For example. Ice will not cool the player below 0 °F (-18 °C).