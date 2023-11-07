### About Temperature
Temperature is the main mechanic of Cold Sweat. Like hunger and health, it is a resource that must be monitored and properly managed. When the player's core temperature reaches a critical point, either too low or too high, the player will begin to take damage and eventually die.

**Most things that affect the player's temperature are part of the world itself. These things are:**
* The temperature of biomes bear the player
* The time of day
* Nearby blocks, such as lava or ice

<br>

### Effects of Temperature
Aside from taking damage, there are a number of unique negative effects given to the player as temperature reaches the threshold, depending on whether the player is too hot or too cold.

**As the player overheats, they will be affected by:**
* Blurred vision
* Lower view distance (fog closing in, similar to blindness)
* Randomly swaying camera

**As the player freezes, they will be affected by:**
* Hearts freezing over, reducing max health regeneration
* Slower movement & mining speed
* Reduced attack knockback

<br>

### Monitoring Temperature


<img align="left" src="https://i.imgur.com/OCZ0BOM.png">

#### Ambient Temperature

The current world temperature is displayed to the right of the hotbar. If the player has a thermometer, a more accurate temperature will be displayed in degrees Fahrenheit/Celsius.

When the local world temperature exceeds 100 °F or 38 °C, the player's body temperature will begin to increase. Hot biomes, like Savannas and Deserts, can often exceed this limit. Lava is also extremely hot, and even a small amount of it can cause the player to start overheating.

Likewise, when the local world temperature is below 50 °F or 9 °C, the player's body temperature will begin to decrease. Cold biomes, like Ice Plains or Tundras, often exceed this limit.

The time of day also affects the world's temperature. It is hottest at noon, and coldest at night. Dimensions with no time, like the Nether and End, do not have this mechanic.


The humidity of a biome determines how drastic this swing from "high" and "low" will be. In humid biomes, like the Swamp, the high and low temperatures only have a delta of about 10 °F or 6 °C. Arid biomes, however, like the Desert, have a much more drastic delta of up to 80 °F or 44 °C.

<br>

<img align="left" src="https://i.imgur.com/36qJwjB.png">

#### Body Temperature

The player's body temperature is displayed above the hotbar, represented by a small "steve-head" icon that changes depending one the player's condition. When the player's temperature is in the critical zone, the icon turns into the head of a skeleton and starts shaking. This is the point where the player begins taking damage. 

There is a more accurate temperature gauge in the inventory screen above the player's armor slots. This displays an exact number representing the player's body temperature, rounded to the nearest integer. It works on a scale of -100 to 100, so 0 is normal, 100 is critically hot, and -100 is critically cold.

<br></br>


### Next Topic: ([Mitigation Methods](https://github.com/MikulGamour/Cold-Sweat-Rework-Forge/wiki/Mitigation-Methods))