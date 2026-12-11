Armor can be insulated to reduce the effects of extreme temperatures on the player. There is a variety of insulation items that can be mixed to provide optimal protection against the player's environment.
<br><br>
***

### Applying Insulation

Insulation items are applied at the [sewing table](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Sewing-Table). If the player wishes to remove insulation, [shears](https://minecraft.wiki/w/Shears) can be placed in the insulation slot, removing one insulation item at a time starting from the most recently added item and working backwards.

<details>
  <summary>[Expand] <i>Leather being sewn into a diamond chestplate</i></summary>
  <br>
  <img src="https://imgur.com/ZyYTnRF.png" alt="Sewing GUI" height="500"/>
</details>
<br>

Insulation is measured in cells, shown as bars in the item's tooltip. Most insulation items give one cell of insulation, though there are other items, such as goat fur armor or hoglin hide armor, that provide more. Some items, like wool or rabbit hide, give a partial cell (shown as a half bar).

Each armor piece (i.e. head, chest, legs, feet) has a specific number of slots available for insulation. By default: 

**Helmet has 4**
<br>
**Chest has 6**
<br>
**Legs have 5**
<br>
**Feet have 4**

<br>

Because armor items have a fixed insulation capacity, insulation items that would exceed it cannot be applied. Armor with built-in insulation (such as leather or goat fur armor) uses up its own slots with that insulation by default, leaving fewer slots for sewn insulation. Additionally, if an insulation item is an armor piece (i.e. a leather chestplate), it may only be applied to an armor piece of the same type (another chestplate). 

Finally, insulation items cannot be applied to other insulation items, even if the item is an armor piece (i.e. insulation cannot be applied to a leather chestplate, as it already has insulating properties).

***

### Choosing Insulation Items

There are three general categories of insulation items:

- **Cold ( <img src="https://imgur.com/rZLm3tX.png" width="20"> )**  
Slows the rate at which the player freezes in the cold. Represented by a blue bar.

- **Hot ( <img src="https://imgur.com/rqZJZ8M.png" width="20"> )**  
Slows the rate at which the player overheats in the heat. Represented by an orange bar.

- **Neutral ( <img src="https://imgur.com/FsiHcSX.png" width="20"> )**  
Provides an equal, but less powerful, amount of both hot and cold insulation. Represented by a purple bar.

There is one more special kind of **adaptive** ( <img src="https://imgur.com/Acj7whq.png" width="20"> ) insulation, which slowly changes its properties to become either hot or cold depending on the player's environment. Adaptive insulation is slightly less effective than normal hot/cold insulation.

For a list of options for insulating armor, see [List of Insulation Items](https://github.com/Momo-Softworks/Cold-Sweat/wiki/List-of-Insulation-Items).

### How Insulation Works

Worn insulation grants the **Cold Insulation** and **Heat Insulation** attributes. These are listed in the armor's tooltip with its other attributes:

- One cell of cold insulation gives **+1** Cold Insulation, and one cell of heat insulation gives **+1** Heat Insulation.
- One cell of neutral insulation gives **+0.5** of each.
- One cell of adaptive insulation gives **+0.35** of each while it is neutral. As it adapts, it shifts toward **+0.7** of one and **0** of the other.

Insulation slows how quickly body temperature changes. Cold Insulation slows cooling, and Heat Insulation slows warming. Every 2 points of insulation add the same amount of time it takes to reach a temperature: +2 makes it take twice as long, and +4 three times as long. Negative insulation speeds up the change.

Insulation works for any entity that has temperature, not only players.

### Mixing Insulation Types

As previously explained, these types of insulation items can be mixed on the same piece of armor, allowing powerful customization of the benefits gained. For example, a player might mix hot and neutral insulation items to gain a large benefit against hot environments, while still having a decent benefit in cold environments. Or the player might choose to use exclusively hot insulation items, foregoing benefits in any other climate but maximizing heat resistance.

<details>
  <summary>[Expand] <i>Example of more than one type of insulation on an item</i></summary>
  <br>
  <img src="https://imgur.com/FDYzTqM.png" alt="Cold and neutral insulation" width="400"/>
</details>
<br>