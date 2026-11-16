<table>
<tr>
    <td><img src="https://imgur.com/Hl8f1Uc.png" alt="Boiler" width="90"/></td>
    <td><img src="https://imgur.com/zH5Kfgu.png" alt="Lit Boiler" width="90"/></td>
    <td>

The **Boiler** is a technical block that is used to heat [Waterskins](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Waterskin).<br>
It can also warm up nearby players when equipped with a [Smokestack](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Smokestack).
    </td>
</tr>
</table>

### Usage

Up to 9 waterskins can be placed into the top slots of its GUI, which will gradually increase in temperature if the boiler has adequate fuel, becoming **fully heated after 50 seconds**. If all waterskins are at their maximum temperature, or the boiler does not contain any waterskins, no fuel will be consumed.

The front of the block will appear lit when valid fuel has been given, similar to a furnace. The amount of remaining fuel is indicated by the fuel gauge in its GUI.

When equipped with a [smokestack](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Smokestack), the boiler has the ability to grant nearby players the Warmth effect, up to level V (5), in a similar style to the [hearth](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Hearth). It can be powered from any side to activate this behavior. If "Automatic Boiler" is enabled in `coldsweat/world.toml`, it will instead turn on and off by itself based on the temperature of nearby players.

<details>
  <summary>[Expand] <i>The GUI of a boiler warming five waterskins</i></summary>
  <br>
  <img src="https://imgur.com/x6tDfjY.png" alt="Boiler GUI" width="600"/>
</details>
<br>

### Fueling

The boiler accepts the following items as fuel by default (% of fuel gauge replenished):

* Burnable Planks (1%)
* Burnable Log (4%)
* Dried Kelp Block (4%)
* Coal (5.5%)
* Charcoal (5.5%)
* Magma Block (33%)
* Coal Block (50%)
* Lava (100%)

#### Automation
Fuel items can be automatically inserted by hoppers on the top or side faces. Waterskins can also be extracted by hoppers from the boiler from the bottom.

<br>

### Recipe
The boiler is crafted in a 3x3 crafting grid as below. Polished, cobbled, and regular deepslate can be interchangeably used:

<img src="https://imgur.com/oijpBAZ.png" alt="Boiler recipe" width="300"/>

**Ingredients:**
<br>
Cobblestone (5)
<br>
Normal/Polished/Cobbled Deepslate (3)

<br>

### Properties
#### Block
Required Tool: **Pickaxe**
<br>
Mining Level: **Wood**
<br>
Requires Tool: **Yes**
<br>
Blast Resistance: **10**
<br>
Hardness: **2**
#### Item
Stacks to: **64**