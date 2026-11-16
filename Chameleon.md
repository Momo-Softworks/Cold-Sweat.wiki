<table>
<tr>
    <td><img src="https://imgur.com/RMx8rav.png" alt="Chameleon" width="200"/></td>
    <td><img src="https://imgur.com/T0x3f0t.png" alt="Baby Chameleon" width="170"/></td>
    <td>

The **Chameleon** is a passive, tameable mob that changes color depending on the ambient temperature. It is also a renewable source of [Chameleon Molt](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Chameleon-Molt).
    </td>
</tr>
</table>

### Spawning
Chameleons spawn in tropical and arid (desert-like) biomes by default. Some examples are Deserts and Jungles. Chameleons can also spawn in a variety of similar biomes from other mods, such as those from [Biomes o' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty), [Oh The Biomes You'll Go](https://www.curseforge.com/minecraft/mc-mods/oh-the-biomes-youll-go), and [Terralith](https://www.curseforge.com/minecraft/mc-mods/terralith). 

Note that chameleons do not spawn in particularly inhospitable biomes, like the vanilla Badlands (Mesa), though they can rarely appear in some modded badlands biomes. They also do not spawn in non-tropical forests. Their spawn weight varies depending on the biome, but chameleons generally spawn at a rate of one per 10-15 chunks by default.

<details>
   <summary>[Expand] <i>List of default spawn biomes (and spawn weights)</i></summary>

- Jungle (80)
- Bamboo Jungle (80)
- Sparse Jungle (35)
- Desert (1)

    _**If [Biomes o' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty) is installed:**_

- Lush Desert (3)
- Rainforest (20)
- Rocky Rainforest (15)
- Fungal Jungle (10)
- Tropics (8)
- Outback (2) *(not in 1.20)*

    _**If [Oh the Biomes You'll Go](https://www.curseforge.com/minecraft/mc-mods/oh-the-biomes-youll-go) is installed:**_

- Tropical Rainforest (60)
- Jacaranda Forest (3)
- Guiana Shield (3)
- Crag Gardens (4)
- Atacama Desert (1)
- Cypress Swamplands (3)
- Mojave Desert (1)
- Windswept Desert (2)

    _**If [Oh the Biomes We've Gone](https://www.curseforge.com/minecraft/mc-mods/oh-the-biomes-weve-gone) is installed:**_

- Atacama Outback (2)
- Lush Stacks (8)
- Crag Gardens (40)
- Jacaranda Jungle (30)
- Fragment Jungle (60)
- Tropical Rainforest (60)
- Mojave Desert (3)
- Windswept Desert (2)
- Red Rock Valley (1)
- Ironwood Gour (1)
- Rugged Badlands (1)
- Sierra Badlands (2)

    _**If [Atmospheric](https://www.curseforge.com/minecraft/mc-mods/atmospheric) is installed:**_

- Dunes (0.75)
- Flourishing Dunes (1.5)
- Rocky Dunes (0.75)
- Petrified Dunes (0.5)
- Rainforest (50)
- Sparse Rainforest (40)
- Rainforest Basin (50)
- Sparse Rainforest Basin (30)

    _**If [Terralith](https://www.curseforge.com/minecraft/mc-mods/terralith) is installed:**_

- Red Oasis (3)
- Desert Oasis (3)
- Tropical Jungle (80)
- Arid Highlands (1.5)
- Rocky Jungle (80)
- Brushland (1.5)

    _**If [William Wythers' Expanded Ecosphere](https://www.curseforge.com/minecraft/mc-mods/expanded-ecosphere) is installed:**_

- Cactus Desert (1)
- Tropical Forest (10)
- Tropical Rainforest (80)
</details>

<details>
  <summary>[Expand] <i>A naturally-spawning chameleon in a jungle biome</i></summary>
  <br>
  <img src="https://imgur.com/nW2zvb3.png" alt="Chameleon in a jungle biome" width="500"/>
</details>
<br>

### Taming
A chameleon can be tamed by throwing it a valid item (by default, a spider eye, fermented spider eye, or any fish). There is a 30% chance that the taming will succeed, similar to the [Wolf](https://minecraft.wiki/w/Wolf)'s taming mechanics.

A chameleon can be tamed to multiple players. It will not follow or teleport to trusted players, but the player can right-click the chameleon to mount it on their head. The chameleon can be dismounted by **double-pressing the sneak button**.

When mounted, the chameleon is immune to any sources of damage that their mounted player is also immune to. For example, if a chameleon is mounted on a player with fire resistance, it will not take fire damage. The only exception to this is fall damage, which the chameleon is always immune to when mounted. The chameleon will also not dismount when the player enters water. **Note that these mechanics only applies to players; not other entities.**

<details>
  <summary>[Expand] <i>A tamed chameleon mounted on the player's head</i></summary>
  <br>
  <img src="https://imgur.com/ihqdWEo.png" alt="Chameleon on a player's head" width="400"/>
</details>
<br>

### Usages
The primary use of chameleons is for their [Chameleon Molt](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Chameleon-Molt), which adult chameleons shed roughly once every two in-game days. When a chameleon is about to shed, its skin will slowly fade to a pale-white color over about 30 seconds, after which it will make a sound to signal that it is ready.

By default, a ready chameleon must be **right-clicked** by a player to shed, dropping 1-3 chameleon molt. If no player does so within 5 minutes, the shed will fail and no molt is dropped. Chameleons can be configured to shed automatically by enabling "Chameleons Shed Automatically" in `coldsweat/entity.toml`.

<details>
  <summary>[Expand] <i>A chameleon about to shed</i></summary>
  <br>
  <img src="https://imgur.com/ISWKCYG.png" alt="A chameleon about to shed" width="500"/>
</details>


#### Locating Biomes
Chameleons can also be used to locate certain types of biomes when fed specific items. There are three types of biomes the chameleon can find:
* **Hot Biomes**, when fed dead bush, nether wart, or cactus (`#cold_sweat:chameleon/find_hot_biomes`)
* **Cold Biomes**, when fed snowball, beetroot, or sweet berries (`#cold_sweat:chameleon/find_cold_biomes`)
* **Humid Biomes**, when fed slime ball, fern, large fern, or cocoa beans (`#cold_sweat:chameleon/find_humid_biomes`)

When fed one of these items, the chameleon will locate the nearest corresponding biome and point in that direction with its tail for five minutes. The player can then mount the chameleon to their head, and follow the direction of its tail until they reach the destination. There is a 60-80 second cooldown for feeding other items of the same type, but an item of a different type can be fed immediately if it is not also on cooldown.

<details>
  <summary>[Expand] <i>A chameleon locating the nearest hot biome (Note the direction of the tail)</i></summary>
  <br>
  <img align=left src="https://imgur.com/xaFlKgG.png" alt="Chameleon locating a biome" width="400"/>
  <img src="https://imgur.com/uBHXCqD.png" alt="Chameleon locating a biome" width="400"/>
</details>
<br>

### Breeding
Tamed chameleons can be bred using their taming items (spider eyes, fish, etc) to produce a baby chameleon. Unlike other passive mobs, however, chameleons can only be bred once.

Baby chameleons do not shed at regular intervals like adults, instead shedding 1-3 chameleon molt once they grow. Baby chameleons also do not drop anything when killed.

<br>

### Drops
<table>
<tr>
    <td><img align="center" src="https://i.imgur.com/DSeYkJm.png" alt="Chameleon Molt" width="40"/></td>
    <td>

Chameleon Molt
    </td>
    <td>

1
    </td>
</tr>
</table>