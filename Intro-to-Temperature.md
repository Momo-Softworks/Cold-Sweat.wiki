### About Temperature
Temperature is the main mechanic of Cold Sweat. Like hunger and health, it must be monitored and properly managed. When the player's core temperature reaches a critical point, either too low or too high, the player will begin to take damage and eventually die.

The player's body temperature ranges from between -150 and 150. Note that this range is arbitrary, and doesn't correspond to any real-life temperature unit. 0 is neutral, and anything more than 100 or less than -100 is deadly. This is represented by an icon in the middle of the player's hotbar:

<details>
  <summary>[Expand] <i>The player's body temperature icon as they are heating up</i></summary>
  <br>
  <img src="https://github.com/user-attachments/assets/41ca926d-8e5a-4cc2-87c7-198e4fea9bba" alt="Temp indicator" height="200"/>
</details>

---

### World Temperature

World temperature measures how the player experiences the temperature of a given region in the world. While this measurement is generally consistent for players in the same space, it is calculated individually per-player, and affects them uniquely.

If the world temperature for a player exceeds a specific critical value (normally a lower bound of **50 °F / 10 °C**, and upper bound of **100 °F / 38 °C**), the player's body temperature will begin to decrease or increase respectively. This process is accelerated for more extreme world temperatures. 

**Most things that affect the ambient temperature are part of the world itself. These things are:**
* The temperature of biomes near the player
* The time of day
* Nearby blocks, such as lava or ice
* The current season (if a seasons mod is installed)
* The player's depth underground
* Wetness, caused by water or rain. The player can dry off instantly by using a sponge, which turns it into a wet sponge.
<br>

The current world temperature is represented by a graphic that surrounds the player's body temperature. This will appear as icicles in cold environments, or fire in hot environments.

<details open>
  <summary>[Expand] <i>The world's temperature, as represented in the UI icon</i></summary>
  <br>
  <img src="https://github.com/user-attachments/assets/82711ecf-3c40-4c6c-97fe-3e4dbbb67ec3" alt="Temp indicator" height="100"/>
  <img src="https://github.com/user-attachments/assets/1e4a21ce-9aa3-4569-8c48-aeed54e16c20" alt="Temp indicator" height="100"/>
</details>
<br>

### Acclimation

Over time, the player gradually acclimates to their environment, shifting the range of habitable world temperatures:
* Spending time in **cold** environments lowers the lower bound by up to about 21 °F (11.5 °C), but also lowers the upper bound by up to about 10 °F (6 °C).
* Spending time in **hot** environments raises the upper bound by up to about 21 °F (11.5 °C), but also raises the lower bound by up to about 10 °F (6 °C).

Acclimation is slow, taking about an hour of play to reach its full effect. It gradually wears off when the player spends time in a moderate climate.

---

### Using a Thermometer

If a [thermometer](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Thermometer) is equipped in the player's hotbar, or as a [curio](https://www.curseforge.com/minecraft/mc-mods/curios), a more advanced temperature readout will be displayed:

<details open>
  <summary>[Expand] <i>The expanded temperature readout provided by the thermometer</i></summary>
  <br>
  <img src="https://github.com/user-attachments/assets/2a5e9484-0d59-4457-ba35-845b82e0d174" alt="Temp indicator" height="200"/>
</details>

This readout includes the current ambient temperature, in degrees Fahrenheit or Celsius (right), as well as the player's current body temperature (center).

<br>

----

### Effects of Temperature
Aside from taking damage, there are a number of unique negative effects given to the player as their temperature reaches unsafe levels, depending on whether the player is too hot or too cold.

**As the player overheats, they will be afflicted with:**
* Blurred vision *(increases as the player heats up above 50)*
* Heat fog *(closes in as the player heats up above 50)*
* Randomly swaying camera *(amplified as the player heats up above 50)*

<details>
  <summary>[Expand] <i>The player's vision fading as their temperature increases</i></summary>
  <br>
  <img src="https://github.com/user-attachments/assets/d9e0f588-7cfa-40aa-a62d-aa436a0e6269" alt="Temp indicator" height="600"/>
</details>
<br>


**As the player freezes, they will be afflicted with:**
* Hearts freezing over, reducing max health regeneration *(up to 50% of the player's max health, as the player freezes below -50)*
* Slower movement & mining speed *(amplified as the player freezes below -50)*
* Reduced attack knockback *(amplified as the player freezes below -50)*

<details open>
  <summary>[Expand] <i>The player's health bar, partially frozen over</i></summary>
  <br>
  <img src="https://github.com/user-attachments/assets/3f59d3ac-2209-4b5b-b688-d495517641e4" alt="Temp indicator" height="200"/>
</details>
<br>

<br>