<img align="left" src="https://imgur.com/lzv1GrI.png" alt="Chameleon" height="90"/>
<br>

The **Chameleon** is a passive, tameable mob that changes color depending on the ambient temperature. It is also a renewable source of [Chameleon Molt](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Chameleon-Molt).

<br><br>

### Spawning
Chameleons spawn in tropical and arid (desert-like) biomes by default. Some examples are Deserts and Jungles. Chameleons can also spawn in a variety of similar biomes from other mods, such as those from [Biomes o' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty), [Oh The Biomes You'll Go](https://www.curseforge.com/minecraft/mc-mods/oh-the-biomes-youll-go), and [Terralith](https://www.curseforge.com/minecraft/mc-mods/terralith). 

Note that chameleons do not spawn in particularly inhospitable biomes, like the Badlands (Mesa). They also do not spawn in non-tropical forests. Their spawn weight varies depending on the biome, but chameleons generally spawn at a rate of one per 10-15 chunks by default.

<details>
  <summary>[Expand] <i>A naturally-spawning chameleon in a jungle biome</i></summary>
  <br>
  <img src="https://imgur.com/nW2zvb3.png" alt="Chameleon in a jungle biome" width="500"/>
</details>
<br>

### Taming
A chameleon can be tamed by throwing it a valid item (by default, a spider eye or raw fish). There is a 1/3 chance that the taming will succeed, similar to the [Wolf](https://minecraft.wiki/w/Wolf)'s taming mechanics. Taming items are defined by the `#cold_sweat:chameleon/taming` item tag.

A chameleon can be tamed to multiple players. It will not follow or teleport to trusted players, but the player can right-click the chameleon to mount it on their head. The chameleon can be dismounted by **double-pressing the sneak button**.

When mounted, the chameleon is immune to any sources of damage that their mounted player is also immune to. For example, if a chameleon is mounted on a player with fire resistance, it will not take fire damage. The only exception to this is fall damage, which the chameleon is always immune to when mounted. The chameleon will also not dismount when the player enters water. **Note that these mechanics only applies to players; not other entities.**

<details>
  <summary>[Expand] <i>A tamed chameleon mounted on the player's head</i></summary>
  <br>
  <img src="https://imgur.com/ihqdWEo.png" alt="Chameleon on a player's head" width="400"/>
</details>
<br>

### Usages
The primary use of chameleons is for their [Chameleon Molt](https://github.com/Momo-Softworks/Cold-Sweat/wiki/Chameleon-Molt), which by default is dropped about once per day when the chameleon naturally sheds. During the last two minutes before a chameleon sheds, its skin will slowly fade to a pale-white color. Nothing is dropped upon killing the chameleon.

<details>
  <summary>[Expand] <i>A chameleon about to shed</i></summary>
  <br>
  <img src="https://imgur.com/ISWKCYG.png" alt="A chameleon about to shed" width="500"/>
</details>
<br>

#### Locating Biomes
Chameleons can also be used to locate certain types of biomes when fed specific items. There are three types of biomes the chameleon can find:
* **Hot Biomes**, when fed dead bush, nether wart, or cactus (`#cold_sweat:chameleon/find_hot_biomes`)
* **Cold Biomes**, when fed snowball, beetroot, or sweet berries (`#cold_sweat:chameleon/find_cold_biomes`)
* **Humid Biomes**, when fed slime ball, ink_sac, or cocoa beans (`#cold_sweat:chameleon/find_humid_biomes`)

When fed one of these items, the chameleon will locate the nearest corresponding biome and point in that direction with its tail for five minutes. The player can then mount the chameleon to their head, and follow the direction of its tail until they reach the destination. There is a one-minute cooldown for feeding other items of the same type, but an item of a different type can be fed immediately if it is not also on cooldown.

<details>
  <summary>[Expand] <i>A chameleon locating the nearest hot biome (Note the direction of the tail)</i></summary>
  <br>
  <img align=left src="https://imgur.com/xaFlKgG.png" alt="Chameleon locating a biome" width="400"/>
  <img src="https://imgur.com/uBHXCqD.png" alt="Chameleon locating a biome" width="400"/>
</details>
<br>