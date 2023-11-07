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

The ambient temperature is located to the right of the hotbar at all times. The frame around the temperature will change depending on the conditions outside to clearly convey what different temperatures mean.  

When the ambient temperature exceeds 101 °F or 38 °C (customizable), your body temperature will slowly begin to rise. The number indicating the temperature will turn red and begin shaking if the ambient temperature is critical. Hot biomes, like Savannas and Mesas, might require some cold Waterskins to traverse safely.

Likewise, when the ambient temperature is below 50 °F or 9 °C (customizable), your body temperature will slowly begin to fall. The number indicating the temperature will turn dark-blue and begin shaking if the ambient temperature is critical.

The time of day is also responsible for a large portion of what makes up the ambient temperature. It is hottest at noon, adding up to 10 °F (6 °C) to the total. It is coldest at midnight, where it can be up to 10 °F (6 °C) colder.  

Hot, sandy biomes like the Desert unique in that they are unbearably hot during the day, but bitingly cold at night. This is by design, as real deserts are very similar because heat does not stay in the loose sand for long.

<br></br>

<img align="left" src="https://i.imgur.com/36qJwjB.png">

#### Body Temperature

The player's body temperature is displayed above the hotbar, represented by a small "steve-head" icon that changes depending one the player's condition. When the player's temperature is in the critical zone, the icon turns into the head of a skeleton and starts shaking. This is the point where the player begins taking damage. 

There is a more accurate temperature gauge in the inventory screen above the player's armor slots. This displays an exact number representing the player's body temperature, rounded to the nearest integer. It works on a scale of -100 to 100, so 0 is normal, 100 is critically hot, and -100 is critically cold.

<br></br>


### Next Topic: ([Mitigation Methods](https://github.com/MikulGamour/Cold-Sweat-Rework-Forge/wiki/Mitigation-Methods))