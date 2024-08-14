<img align="left" src="https://imgur.com/Cn5b6h5.png" alt="Hearth" width="90"/>
<br><br>

The **Hearth** is a functional block that heats up or cools down nearby blocks. It is the most important block in base-building and long-term temperature management.

<br><br>

### Usage
When given hot fuel items, the hearth will warm up nearby players if their world temperature is below the freezing threshold. Likewise, when given cold fuel items, it will cool down nearby players that are above the overheating threshold. 

Note that the hearth **only** affects the player and consumes fuel when they are in either extreme, and only if it has the correct fuel type.

#### Area Management

The hearth's area-of-effect spreads from the block's location, passing through all non-solid surfaces and filling the room. A solid surface is defined as any face of a block's hitbox that covers the entire 16x16 area. 

For example, oak planks are a solid surface on all sides, but oak stairs are only solid on some sides, but not others. Any block that the hearth spreads to must have a solid roof (solid, as defined above) directly overhead.

The hearth can affect up to 12,000 blocks, with a maximum range of 96 blocks. Note that in a wide-open area, the hearth may not be able to extend to its full 96-block radius in every direction due to the 12,000-block limit.

<details>
  <summary>[Expand] <i>Debug visualization of a hearth's area of effect</i></summary>
  <br>
  <img src="https://i.imgur.com/9k6rFIP.png" alt="A hearth with debug mode in a room" width="800"/>
</details>
<br>

### Fueling
The hearth has two fuel pools: one for hot fuel, which warms up players in cold environments; and one for cold fuel, which cools down players in hot environments. 

<details>
  <summary>[Expand] <i>Default Fuel Items (percentage of fuel gauge replenished)</i></summary>
  <br>

  Hot:
* Coal (3.7%)
* Charcoal (3.7%)
* Burnable Planks (3.7%)
* Burnable Log (33%)
* Coal Block (33%)
* Magma Block (33%)
* Lava (100%)

Cold:
* Snowball (3.7%)
* Clay Ball (3.7%)
* Snow Block (33%)
* Ice (33%)
* Clay Block (33%)
* Powder Snow (33%)
* Water (100%)
* Packed Ice (100%)

</details>

#### Automation

Liquid lava and water can also be piped into the side of the block (except the front or top) for automation. Cold Sweat does not provide pipe blocks, but pipes from most automation mods should work, such as BuildCraft, Create, or Integrated Dynamics.

Water and Lava can be drained from the Hearth on certain sides. Only lava can be drained from the bottom, and only water can be drained from the sides (except the front or top). Fuel can be inserted on any valid side.

<br>

### Recipe
The hearth is crafted in a 3x3 crafting grid as below:

<img src="https://imgur.com/MJFceF3.png" alt="Hearth recipe" width="300"/>

**Ingredients:**
<br>
Smokestack (1)
<br>
Nether Brick (3)
<br>
Iron Ingot (1)
<br>
Soul Sand (2)

<br>

Old Recipe (pre-2.3):

<img src="https://imgur.com/2cBCzvm.png" alt="Old hearth recipe" width="300"/>

<br><br>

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
Stacks to: **1**