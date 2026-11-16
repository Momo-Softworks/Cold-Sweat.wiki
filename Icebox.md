<table>
<tr>
    <td><img src="https://imgur.com/bkWBBcM.png" alt="Icebox" width="90"/></td>
    <td><img src="https://imgur.com/7RlApyA.png" alt="Frosted Icebox" width="90"/></td>
    <td>

The **Icebox** is a technical block that is used to cool [Waterskins](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Waterskin).<br>
It can also cool down nearby players when equipped with a [Smokestack](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Smokestack).
    </td>
</tr>
</table>

### Usage

Up to 9 waterskins can be placed into the top slots of its GUI, which will gradually decrease in temperature if the icebox has adequate fuel, becoming **fully cooled after 50 seconds**. If all waterskins are at their minimum temperature, or the icebox does not contain any waterskins, no fuel will be consumed. Food items can also be stored in these slots.

When equipped with a [smokestack](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Smokestack), the icebox has the ability to grant nearby players the Frigidness effect, up to level V (5), in a similar style to the [hearth](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Hearth). It can be powered from any side but the top to activate this behavior. If "Automatic Icebox" is enabled in `coldsweat/world.toml`, it will instead turn on and off by itself based on the temperature of nearby players.

<details>
  <summary>[Expand] <i>The GUI of an icebox cooling five waterskins</i></summary>
  <br>
  <img src="https://imgur.com/GPaPtIz.png" alt="Boiler GUI" width="600"/>
</details>

Ice and mist will appear to form on the sides of the block when valid fuel has been given. The amount of remaining fuel is indicated by the fuel gauge in its GUI.
<br><br>

### Fueling

The icebox accepts the following items as fuel by default (% of fuel gauge replenished):

* Snowball (1%)
* Clay Ball (3.7%)
* Snow Block (4%)
* Powder Snow (10%)
* Ice (25%)
* Clay Block (33%)
* Packed Ice (100%)

#### Automation
Fuel items can be automatically inserted by hoppers on the top or side faces. Waterskins can also be extracted by hoppers from the bottom.
<br><br>

### Recipe
The icebox is crafted in a 3x3 crafting grid as below. All variants of planks can be interchangeably used:

<img src="https://imgur.com/FpYNh2s.png" alt="Boiler recipe" width="300"/>

**Ingredients:**
<br>
Cobblestone Slab (3)
<br>
Any Wooden Planks (5)

<br>

### Properties
#### Block
Required Tool: **Axe**
<br>
Mining Level: **Wood**
<br>
Requires Tool: **No**
<br>
Blast Resistance: **5**
<br>
Hardness: **2**
#### Item
Stacks to: **64**