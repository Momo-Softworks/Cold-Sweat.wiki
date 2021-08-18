Cold Sweat is currently undergoing a complete back-to-front overhaul to make it more streamlined, fix hacky programming, introduce inter-mod compatibility, and make future development easier. This does unfortunately mean that development on the current version of Cold Sweat has slowed down substantially, but it will all be worth it when the 2.0 update finally drops.

Aside from backend improvements, there are a number of balancing and quality-of-life improvements that have already been implemented in development.  


<details>
<summary><b>Here is a complete list of my progress on the overhaul/what has been changed</b></summary>
<code>

- **Reworked how temperature works in its entirety. You, the player, probably won't see much change, but this new system is completely different under the hood**
    - Each thing that can affect your temperature (the biome you're in, the time of day, nearby blocks, etc.) is stored in a list attached to the player. 
    - This is a much more modular approach than the previous hard-coded method, and it also means that it should be easy for other mod developers to add inter- 
         mod compatibility between Cold Sweat and other mods (Serene Seasons, for example). It will also make adding new features on my end easier in the future, too!

- **Re-implemented the ambient temperature gauge (the one beside the hotbar)**
    - It's been redesigned to work with the new temperature system
    - This one is functionally identical to the current one, but I don't have any fancy overlays added yet, so it's just plain text
    - The ambient temperature gauge might not stick around forever, though, for balancing reasons I will disclose later.

- **Re-added ambient temperature affecting body temperature**
    - This is about the same as it was before. The area that is sampled is slightly larger but the same number of samples are made
- **Re-added time of day affecting body temperature**
    - This is exactly the same as it was before. Deserts (biomes tagged with HOT and SANDY) still experience more drastic temperature swings
- Weather now affects temperature
    - Temperature is normal when it's sunny, colder when it's raining, and even colder when it's snowing
- **Re-added the Boiler**
    - Most of the functionality is the same, but there are some small changes:
        - The boiler no longer consumes fuel when it is not actively heating up a Waterskin
        - The total fuel capacity is less, and fuel items are proportionally worth less fuel
        - The items that the boiler recognizes as fuel, as well as their fuel values, can be configured via config files
        - These changes will also be applied to the Ice Box when it is finished
- **Damage done by having a critical body temp now scales with difficulty**
- **Re-added Waterskins**
    - When you fill them, their initial temperature is now based on the temperature of the biome that the water is from
    - Filled Waterskins are in your hotbar will slowly cool/warm you, but they will also slowly lose their potency
        - Filled Waterskins in your main inventory do not do this
    - More smart with how they are placed in the inventory when you fill/empty them (namely, they will try to stay in your hand or stack when possible)
- **Re-added the "steve-head' temperature gauge**
    - It now has additional animations and stages for more precision
    - Fine-tuned some of the textures for consistency/clarity
    - Its position on-screen will be able to be changed in the future
</code>
</details>

There are also some features that are conceptually planned but have not been fully realized yet:  

<details>
<summary><b>Future additions</b></summary>
<code>

If you've read the [Blocks] section of the wiki, you've likely seen that the Hearth will be getting an overhaul of its own when Cold Sweat 2.0 comes out. This is to do something about the fact that gaining near-total immunity via the hearth is an early-game venture, and from that point the danger of the mod drops off significantly.
<br></br>
The details of this change have not been completely ironed out, but here's a general idea of how it will work on a conceptual level:
- There will be 3 tiers of "hearth" that progressively give more resistance to the elements (I use "hearth" in quotations because the other tiers will likely be called something different)

- The first tier will likely be a revamped version of the current hearth. It will be significantly less effective against the elements, have a smaller radius, and require both cold and hot items to function properly.

- The second tier will be a marked upgrade from the first, with a much larger radius and more cooling/heating potential. It should also be able to accept more items as fuel be able to process those items more efficiently, like crude oil vs. gasoline. It will again require both hot and hold items to operate properly

- I have big plans for the third tier, which is easily the thing I'm the most excited about making. It will be a rather large multi-block structure that has to be pumped full of various hot and cold fuel items into its deep reservoir to function. 

    It'd be fun if it relied on some kind of unstable ender technology that has to be monitored or else it would malfunction or something, so it's not quite set-and-forget. It would obviously be an end-game item for when the player is already powerful enough that they shouldn't still be bound by the effects of temperature. It will have a much larger radius than the current hearth and provide complete immunity to the elements
</code>
</details>