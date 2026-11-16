Depth is a factor of the world that can influence the player's temperature. The world is broken up into vertical "regions", which have different properties and y-level ranges. By default, there are four main vertical regions of the world:

* **Between the maximum world height and ground level:**
    * Temperature gradually becomes colder as the player climbs, at a rate that depends on the temperature of the biome below. 
    * In a temperate biome, this rate is about 1 °F (0.55 °C) per 6 blocks.

* **Between ground level and 20 blocks below ground level:**
    * Temperature gradually changes from the temperature of the biome at the surface to 60 °F (16 °C)

* **Between 21 blocks below ground level and bedrock:**
    * Temperature gradually rises from 60 °F (16 °C) to 90 °F (32 °C), changing quickly at first and leveling off with depth

* **Below bedrock:**
    * Temperature quickly falls toward absolute zero

<br>

## Calculations

### Depth

The player's depth is calculated by sampling the height of ground level at 49 points, spaced 10 blocks apart, within a 60x60-block area around the player. Using many samples in an area around the player ensures smooth transitions in temperature as the player explores underground, or as they enter the mouth of a cave.

<details>
  <summary>[Expand] <i>A graphic of the depth formula's search radius</i></summary>
  <br>
  Below is a rough depiction of the formula's search pattern. White dots represent the positions of each sample, with the black dot in the middle representing the player's current location.
  <br><br>
  The red squares represent the weight of each region in the calculation. Brighter areas hold more weight in determining the player's average depth:
  <br><br>
  <img src="https://imgur.com/eeKl7TN.png" alt="Chameleon in a jungle biome" width="500"/>
  <br>
</details>

*Note:*
> These values are weighted according to their distance from the player, so the world height of an area 30 blocks away will have less of an impact than the height of the world at the player's current X and Z coordinates.

These values are then averaged (according to their relative weights) and compared against player's current y-level to get their average depth.

Finally, the player's depth is offset by the level of sky light at their position, minus 4. For example, if the sky light at the player's position is 15, then the player will be perceived to be 11 blocks higher than they are. This accounts for the fact that the player would not be as well protected when they are exposed to air.

### Altitude

Altitude is much more straightforward to calculate. Temperature decreases at a linear rate as the player travels up from ground level to the build limit. At the maximum altitude, the temperature is blended 8% of the way toward absolute zero, which is roughly 40 °F (22 °C) colder than at ground level in a temperate biome.
